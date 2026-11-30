# 🔌 Airlock Microgateway MCP with Airlock IAM

<p align="left">
  <img src="https://raw.githubusercontent.com/airlock/microgateway/main/media/Microgateway_Labeled_AlignRight.svg" alt="Microgateway Logo" width="250">
</p>

This scenario extends the [Airlock Microgateway Running Example](https://github.com/airlock/microgateway-running-example) with **Airlock IAM** as the authorization server for MCP clients. This guide deploys **IAM with MariaDB**, protects the external **GitHub MCP server**, and adds optional **dynamic routing** to replicated pods of a local MCP server.

## Prerequisites

Start with a fully deployed and working [official Airlock Microgateway Running Example on Kubernetes](https://github.com/airlock/microgateway-running-example/blob/main/README-k8s.md), including cert-manager with ListenerSet certificate issuance enabled. Use the same Kubernetes context and a Microgateway license that covers authentication and the MCP features used here.

You also need an [Airlock IAM license and registry pull credentials](https://github.com/airlock-presales/iam-kubernetes-example), Python 3 and curl for the checks, and Node.js/npm for MCP Inspector. A GitHub PAT is needed for the GitHub backend. The local echo demo can run without a PAT.

### Apply the MCP settings to the existing gateway

Run the commands below from the **MCP repository root**. The gateway patch enables external-name services for GitHub and the Envoy extension used to parse MCP requests. The telemetry patch sets the JSON access-log format with MCP fields and preserves the existing tracing configuration. Reapply the patches if a shared setup update resets these settings.

```bash
kubectl -n airlock-gateway wait --for=condition=Programmed gateway/airlock-gateway --timeout=120s
kubectl -n airlock-gateway patch gatewayparameters gatewayparameters --type=merge \
  --patch-file manifests/platform-patches/gatewayparameters.yaml
kubectl -n airlock-gateway patch telemetry gateway-telemetry --type=merge \
  --patch-file manifests/platform-patches/telemetry.yaml
mkdir -p .local/mcp
chmod 700 .local/mcp
```

## 🖼 Architecture Overview

**Component map** — this shows connections, not the order of requests:

```mermaid
flowchart LR
    C[MCP client] -->|HTTPS| G[Airlock Microgateway]
    B[Browser] -->|HTTPS| G
    G -->|IAM routes and JWKS| I[Airlock IAM]
    I <-->|User and OAuth data| D[MariaDB]
    G -->|Static route| H[GitHub MCP server]
    G -->|Dynamic route via ClusterIP Service| E[mcp-echo Service]
    E --> P1[Echo MCP pod 1]
    E --> P2[Echo MCP pod 2]
```

**Numbered request flow** — follow this sequence from top to bottom. It starts with an MCP request without an access token and shows discovery for a client without cached metadata. The client ID is preconfigured in Inspector as described below.

<p align="center">
  <img src="media/Airbert’s_Token_Exchange_Adventure.gif" alt="Animation">
</p>

```mermaid
sequenceDiagram
    autonumber
    participant C as MCP client
    participant B as Browser
    participant G as Microgateway
    participant I as Airlock IAM
    participant D as MariaDB
    participant S as MCP backend

    Note over C,I: Authentication challenge and endpoint discovery
    C->>G: POST /mcp without an access token
    G-->>C: 401 Unauthorized with WWW-Authenticate resource_metadata URL
    C->>G: GET /.well-known/oauth-protected-resource/mcp
    G->>G: Backendless metadata route generates a local 500
    G->>G: CustomResponsePolicy replaces it with 200 and metadata JSON
    G-->>C: 200 OK with MCP resource and IAM authorization server issuer
    C->>G: GET the IAM issuer's OpenID discovery document
    G->>I: Forward discovery request to IAM Service
    I-->>G: 200 OK with authorization and token endpoint metadata
    G-->>C: 200 OK with IAM discovery JSON

    Note over C,D: Sign-in and authorization code
    C->>C: Create state, PKCE verifier and S256 challenge
    C->>B: Open authorization URL with state and challenge
    B->>G: Request IAM authorization endpoint over HTTPS
    G->>I: Forward authorization request to IAM Service
    I-->>G: Return login page and flow information
    G-->>B: Return IAM login page
    B->>G: Submit login through IAM UI
    G->>I: Forward login request
    I->>D: Read user record and account state
    D-->>I: Return user data
    I->>I: Check credentials and complete the login flow
    I->>D: Persist OAuth authorization state
    D-->>I: Confirm persistence
    I-->>G: Return callback instruction with authorization code
    G-->>B: Relay IAM callback instruction
    B->>C: Navigate to localhost callback with code and state
    C->>C: Verify the returned state

    Note over C,I: Exchange the code for an access token
    C->>G: Token request with code, redirect URI and PKCE verifier
    G->>I: Forward token request to IAM Service
    Note over I,D: IAM also reads and updates OAuth state during this exchange
    I->>I: Validate code and PKCE, then issue signed access token
    I-->>G: 200 OK with token response
    G-->>C: 200 OK with token response over HTTPS

    Note over C,S: Retry the MCP request with authentication
    C->>G: Retry MCP request with IAM access token
    opt Signing public keys need fetching or refreshing
        G->>I: Request JWKS through internal IAM Service
        I-->>G: Return signing public keys
    end
    G->>G: Verify signature, issuer, audience, expiry and access policy
    G->>S: Forward an allowed request to the selected backend
    S-->>G: 200 OK with MCP response
    G-->>C: 200 OK with MCP response
```

Solid arrows are requests/actions; dashed arrows are responses. IAM's login UI makes several page/API requests, grouped here into a login exchange. Database arrows summarize the configured persistence, rather than individual SQL transactions. The callback instruction may be returned through the UI's flow response; the browser then navigates to the client's registered localhost callback.

The initial **401** challenges the client to authenticate; it does not redirect the browser. The **500 → 200** replacement happens only inside Microgateway on the separate metadata route. The client receives **200 with JSON**, reads the IAM issuer, retrieves IAM's discovery document through Microgateway, and then starts browser authorization. IAM is not involved in serving the MCP resource metadata. Subsequent MCP discovery and tool calls also carry the access token and pass through the gateway's validation.

MariaDB returns data **to IAM** and confirms persisted state. IAM performs authentication and resumes the OAuth flow. The browser callback happens only after IAM returns the authorization-code instruction through Microgateway. Passwords are entered into IAM's browser UI; the MCP client exchanges the returned code using its PKCE verifier.

In this sequence, **MCP backend** means GitHub for the static endpoint or an echo pod selected through the `mcp-echo` ClusterIP Service for the dynamic endpoint. For static routing, Microgateway substitutes the GitHub PAT upstream. For dynamic routing, Microgateway uses the Service's available backend endpoints; each replica exposes the same `echo` tool. Failed authentication or authorization stops the request at the gateway; it is not forwarded to a backend.

**How the components work together:**

- **IAM** authenticates the user and issues a signed access token to the MCP client. MariaDB stores IAM users and OAuth data; the signing keystore persists on IAM's own volume.
- **Microgateway** validates the token's signature, issuer, audience and expiry before allowing MCP traffic.
- **Static routing** forwards requests to the fixed GitHub MCP backend. A separate GitHub PAT authenticates the gateway's upstream requests; the IAM token is not sent to GitHub.
- **Dynamic routing** forwards authenticated requests directly to echo MCP pods using a Kubernetes ClusterIP Service and its label selector. Kubernetes tracks ready pods as replicas scale or are replaced; Microgateway updates its backend endpoints without changing the HTTPRoute.
- **Adminapp** is reachable through Microgateway without gateway authentication or content-security protection. IAM's own administrator login remains enabled.

**IAM login and token requests also pass through Microgateway.** The browser and MCP client use `https://iam-mcp-127-0-0-1.nip.io:8443`; they do not use IAM's internal Service address. “Browser login and PKCE” describes the OAuth flow, not an additional Service or a direct client-to-IAM network connection.

| Network step | Kubernetes resource | Connection |
|---|---|---|
| Workstation → gateway | `airlock-gateway/airlock-gateway` Service, type `LoadBalancer` | HTTPS on port 8443 |
| Gateway → IAM | `mcp/airlock-iam` Service, type `ClusterIP` | HTTP on port 8080, selected by the `airlock-iam` HTTPRoute for `/auth-login` |
| Gateway → signing public keys | Same IAM ClusterIP Service | Internal JWKS request on port 8080 |

TLS terminates at Microgateway. The gateway preserves the public URL in forwarding headers, so IAM advertises the external HTTPS endpoints. IAM's Service also declares an internal HTTPS port, but this HTTPRoute uses port 8080. The browser's localhost OAuth callback returns to the MCP client; it is separate from the routed IAM endpoints.

## 🌐 Application Access

| Application | URL |
|---|---|
| IAM Adminapp | https://iam-mcp-127-0-0-1.nip.io:8443/auth-admin/ |
| IAM Loginapp | https://iam-mcp-127-0-0-1.nip.io:8443/auth-login/ |
| IAM Logout | https://iam-mcp-127-0-0-1.nip.io:8443/auth-login/ui/app/auth/logout |
| Static GitHub MCP | https://github-mcp-iam-127-0-0-1.nip.io:8443/mcp |
| Static resource metadata | https://github-mcp-iam-127-0-0-1.nip.io:8443/.well-known/oauth-protected-resource/mcp |
| Dynamic echo MCP | https://mcp-iam-127-0-0-1.nip.io:8443/mcp |
| Dynamic resource metadata | https://mcp-iam-127-0-0-1.nip.io:8443/.well-known/oauth-protected-resource/mcp |

These names resolve to loopback. If the gateway is not already reachable at `127.0.0.1:8443`, run `kubectl -n airlock-gateway port-forward svc/airlock-gateway 8443:8443` in a separate terminal after publishing the ListenerSet.

---

## 🛡️ Prepare the IAM Namespace, License and Pull Credentials

```bash
kubectl apply -f manifests/namespace.yaml
```

Place the IAM license at `.local/mcp/iam-license.txt` and the registry Docker configuration at `.local/mcp/iam-dockerconfig.json`. For a new installation:

```bash
kubectl -n mcp create secret generic airlock-iam-license \
  --from-file=license.txt=.local/mcp/iam-license.txt

kubectl -n mcp create secret generic iam-pull-secret \
  --type=kubernetes.io/dockerconfigjson \
  --from-file=.dockerconfigjson=.local/mcp/iam-dockerconfig.json
```

The license is mounted into IAM as `/home/airlock/iam/license.txt`. The pull Secret must exist in `mcp`, where the IAM pod runs. Reuse existing Secrets rather than overwriting them or exposing their contents.

## 🗄️ Prepare MariaDB and IAM Secrets

Generate fresh database credentials and IAM crypto values once for a new set of persistent volumes:

```bash
python3 scripts/create-mcp-secrets.py
kubectl -n mcp apply -f .local/mcp/secrets.yaml
```

The helper creates the private local Secret file on the first run and reuses it on later runs. The separate `kubectl apply` command deploys the Secrets. Keep the file with the matching volumes so the database and signing keystore retain their credentials.

Before deploying, inspect the wiring:

| File or setting | Connection to inspect |
|---|---|
| [IAM StatefulSet](manifests/iam/statefulset.yaml) | `IAM_DB_DRIVER_CLASS`, `IAM_DB_URL`, `IAM_DB_USER`, `IAM_DB_PASSWORD` |
| `mariadb-credentials` Secret references | The same account credentials are supplied to MariaDB and IAM |
| [IAM packaging](manifests/iam/kustomization.yaml) | The JDBC driver is mounted into IAM's common libraries |
| [Database packaging](manifests/iam/mariadb/kustomization.yaml) | Schema and demo accounts initialize an empty database volume |
| [IAM bootstrap configuration](manifests/iam/iam-mcp.yaml) | The JDBC pool binds its properties to the environment variables |

The JDBC URL points to `mariadb.mcp.svc.cluster.local`. MariaDB owns the account and data; changing a Secret alone does not change an existing database password. The schema initialization files run only when the database volume is empty.

## 🚀 Deploy IAM and MariaDB

```bash
kubectl apply --server-side -k manifests/iam

kubectl -n mcp rollout status statefulset/mariadb --timeout=180s
kubectl -n mcp rollout status statefulset/airlock-iam --timeout=180s
kubectl -n mcp wait --for=condition=Ready certificate/mcp-gateway-tls --timeout=120s
kubectl -n mcp get pods,pvc
```

On first startup, MariaDB creates its schema and demo accounts. IAM initializes its instance and persistent signing keystore, then copies the prepared configuration from `iam-mcp-config`. On later starts it retains the active configuration and key on its own volume. Updating the bootstrap ConfigMap does not overwrite an existing instance.

The [IAM manifests](manifests/iam) also publish `/auth-login` and `/auth-admin`, and install the ListenerSet and inspection filter used by both routes to MCP backends. The Running Example's cert-manager uses `cluster-ca-issuer` to issue `mcp-gateway-tls` for the demo hostnames.

Adminapp uses its own IAM administrator login. Public IAM URLs remain HTTPS, while the gateway's internal IAM and JWKS connection uses the Service on port 8080.

## 🌐 Publish Static GitHub MCP

```bash
kubectl apply -k manifests/static
kubectl -n mcp get httproute github-mcp
```

The [static manifests](manifests/static) publish the GitHub MCP route and its protected-resource metadata. The route uses IAM access tokens, applies the demo tool and email policy, and forwards requests to the fixed GitHub backend over verified TLS.


> [!NOTE]
> Reapplying the GitHub route restores its PAT placeholder. Apply the real upstream token after deploying these resources, and avoid reapplying that route during unrelated IAM changes.

## 🔏 Trust the Lab Certificate

Export only the public CA certificate:

```bash
kubectl -n mcp get secret mcp-gateway-tls \
  -o jsonpath='{.data.ca\.crt}' | base64 -d > .local/mcp/iam-mcp-ca.crt

curl --cacert .local/mcp/iam-mcp-ca.crt \
  https://github-mcp-iam-127-0-0-1.nip.io:8443/.well-known/oauth-protected-resource/mcp
```

The JSON should identify the static GitHub MCP resource and IAM issuer. Trust this CA in the browser used for login and in the MCP client; no private key is needed and TLS verification should remain enabled.

## 🔐 Inspect IAM in the Config Editor

Open **[IAM Adminapp](https://iam-mcp-127-0-0-1.nip.io:8443/auth-admin/)** and sign in with the seeded lab administrator:

| Account | Password | Purpose |
|---|---|---|
| `admin` | `Start123!` | IAM administration and configuration |
| `user1` | `Start123!` | Email `user1@example.org`, outside the demonstration tool-policy domain |
| `user2` | `Start123!` | Email `user2@airlock.com`, permitted with matching tool headers |

These are disposable demonstration accounts; do not expose the lab publicly with them.

In the **Config Editor**, inspect Loginapp's OAuth/OIDC authorization servers:

| Setting | Static GitHub | Dynamic echo |
|---|---|---|
| Authorization server ID | `mcp` | `mcp-dynamic` |
| Public client ID | `mcp-demo` | `mcp-dynamic-demo` |
| Client secret | None | None |
| Flow | Authorization code with mandatory PKCE S256 | Same |
| Exact callbacks | `http://localhost:6274/oauth/callback`, `http://127.0.0.1:6274/oauth/callback` | Same |
| Access-token audience | Static GitHub MCP URL | Dynamic MCP URL |

The dynamic client is prepared in IAM; its server pods and public route are deployed in the optional step below. Inspect the signed JWT access-token format, subject/email claims and audience. Microgateway uses access tokens, not ID tokens, as MCP credentials.

Both browser authorization and the client's code exchange traverse Microgateway. The browser's localhost callback returns the authorization code to the MCP client, which exchanges it with its PKCE verifier through the gateway.

## 🔑 Configure the GitHub PAT from a File

Save a narrowly scoped GitHub PAT on one line in `.local/mcp/github_pat.txt`. The helper updates the upstream Authorization header on `mcp/github-mcp`. Pass `--token-file` to use a different file or `--context` to select another Kubernetes context.

```bash
python3 scripts/set-mcp-github-token.py --set-pat
```

The applied PAT is readable by anyone with read access to the HTTPRoute.

## 🔌 Connect to Static GitHub MCP

Start Inspector after exporting the CA:

```bash
bash scripts/start-mcp-inspector.sh
```

The launcher supplies the CA to the Inspector process; browser trust must still be configured separately.

In Inspector:

1. Select **Streamable HTTP** and enter the static GitHub MCP URL from the access table.
2. In **Server Settings → OAuth Settings**, set client ID **`mcp-demo`**, leave **Client Secret** and **Scopes** empty, and uncheck **Request refresh token**. Inspector handles PKCE S256 automatically.
3. Connect, sign in through IAM as `user2`, initialize and discover tools.
4. Call the read-only `get_me` tool to exercise IAM → Microgateway → GitHub.

This IAM configuration accepts empty scopes and always grants `profile` and `email`. It does not issue refresh tokens.

To switch from `user1` to `user2` after testing the GitHub tool policy:

1. Open [IAM Logout](https://iam-mcp-127-0-0-1.nip.io:8443/auth-login/ui/app/auth/logout) in the same browser profile you used to sign in.
2. In Inspector, select the GitHub MCP server and open **Server Settings → Authorization**. Use **Clear OAuth state and disconnect** to discard Inspector's saved access token.
3. Reconnect, sign in as `user2`, and retry `get_me`.

IAM logout ends the browser session. Clearing Inspector's OAuth state ensures that the next connection starts a fresh sign-in.

For a repeatable API/protocol check:

```bash
python3 scripts/check-mcp.py
```

It prompts for an IAM test password and verifies PKCE login, MCP initialization, tool discovery and `get_me`. Tokens/cookies stay in memory. Connection settings are also recorded in [the static client profile](inspector/inspector-connection.json).

## 🔀 Add Dynamic MCP Routing

This example routes directly to a replicated echo MCP server through a Kubernetes **ClusterIP Service**. Its label selector identifies the server pods, and Kubernetes updates the ready endpoints as pods are added or replaced. Every replica exposes the same `echo` tool.

Inspect the resources before deploying:

| Resource | Purpose |
|---|---|
| [Echo Deployment and Service](manifests/dynamic/servers.yaml) | Two stateless replicas; the Service selects pods labeled `app: mcp-echo` |
| [Dynamic HTTPRoute](manifests/dynamic/route.yaml) | Sends `/mcp` directly to the `mcp-echo` Service on port 8000 |
| [Access policy](manifests/dynamic/accesscontrolpolicy.yaml) | Requires an IAM access token for the dynamic resource |
| [MCP inspection policy](manifests/dynamic/policies.yaml) | Enables MCP parsing inside Microgateway |

```bash
kubectl apply --server-side -k manifests/dynamic
kubectl -n mcp rollout status deployment/mcp-echo --timeout=180s
kubectl -n mcp get pods -l app=mcp-echo
kubectl -n mcp get service mcp-echo
kubectl -n mcp get endpointslices \
  -l kubernetes.io/service-name=mcp-echo
```

Use the dynamic MCP URL. In this server's **Server Settings → OAuth Settings**, set client ID **`mcp-dynamic-demo`**, leave **Client Secret** and **Scopes** empty, and uncheck **Request refresh token**. Inspector handles PKCE S256 automatically. Its authorization server is `mcp-dynamic`, with an issuer/audience distinct from static GitHub. Microgateway authenticates requests before forwarding them directly to an echo pod. The local server has no separate public route.

Discover the `echo` tool and call it with `{"text":"Hello through Microgateway"}`. The result is the same text. The response header `X-MCP-Backend-Pod` identifies the serving replica; the server takes this value from its Kubernetes pod name.

```bash
python3 scripts/check-mcp.py --dynamic
```

The check verifies IAM PKCE, resource discovery, unauthenticated rejection, the `echo` catalog, fresh echo calls, unknown-tool rejection and token isolation from the static endpoint. It prints the backend pod names observed across its requests. See [the dynamic client profile](inspector/inspector-dynamic-connection.json).

### Observe Backend Changes

Scale the server and inspect its endpoints. The HTTPRoute and public URL stay the same:

```bash
kubectl -n mcp scale deployment/mcp-echo --replicas=3
kubectl -n mcp rollout status deployment/mcp-echo --timeout=180s
kubectl -n mcp get pods -l app=mcp-echo
kubectl -n mcp get endpointslices \
  -l kubernetes.io/service-name=mcp-echo
python3 scripts/check-mcp.py --dynamic --samples 24
```

Replace the server pods with a rolling restart, then run the check again. The reported backend names should now belong to the replacement pods:

```bash
kubectl -n mcp rollout restart deployment/mcp-echo
kubectl -n mcp rollout status deployment/mcp-echo --timeout=180s
kubectl -n mcp get pods -l app=mcp-echo
python3 scripts/check-mcp.py --dynamic --samples 24
kubectl -n mcp scale deployment/mcp-echo --replicas=2
kubectl -n mcp rollout status deployment/mcp-echo --timeout=180s
```

This server is stateless, so each request can use any ready replica. Stateful MCP servers need an appropriate session-routing design when replicated.

## 📊 Inspect MCP Activity

Install the MCP dashboards in the existing monitoring stack.

```bash
kubectl apply -k manifests/observability
```

Open Grafana's **Airlock Microgateway** folder to find **Access Control MCP Logs**, **Access Control MCP Metrics**, and **MCP - Geo Demo**. Select the existing Loki and Prometheus data sources if prompted.

Example Loki query:

```logql
{container="airlock-microgateway-engine"} |= "envoy.access" | json | mcp_method != ""
```

Use the dashboards to follow MCP methods and tool calls and to see the corresponding IAM authentication and gateway authorization decisions.

### Demo origin countries

After applying the dashboard manifests above, run this from the repository root to add three sample countries:

```bash
python3 scripts/inject-mcp-geo-demo.py
```

Open **Airlock Microgateway MCP - Geo Demo** and select a time range that includes the run. The map shows synthetic samples for Switzerland, Germany, and the US. The script uses the Running Example’s Prometheus ingress by default. For a local Prometheus port-forward, pass `--prometheus-url http://127.0.0.1:9090`.

## 📝 Configuration Ownership and Updates

**Kubernetes and IAM Config Editor do not synchronize changes automatically.** Ownership is per setting:

| Setting | Change it in | Apply the change |
|---|---|---|
| Database endpoint/user and externally supplied passwords/keys | Kubernetes manifests/Secrets | Coordinate the database/keystore change when necessary, then replace the IAM pod |
| Non-bound OAuth clients, callbacks and flows | [IAM configuration](manifests/iam/iam-mcp.yaml) | Deploy the reviewed changes with the activation helper below |
| Gateway routes, certificates and backends | Kubernetes manifests | Apply the relevant resources and restore the PAT if its route was reapplied |

IAM already lists environment bindings in the **Variables** tab. The binding identifies an external startup value; editing its fallback does not update a Kubernetes Secret. Sensitive fallbacks use `[FILE]` references to the same Secret, allowing native validation without storing passwords in YAML. Read-only `subPath` files and process environment values refresh together on pod replacement.

Changing a Secret does not rotate an existing MariaDB account or the persistent signing keystore. Keep the private local credential backup synchronized after a reviewed rotation. Editor saves persist on IAM's volume; the bootstrap ConfigMap only initializes new instances.

For a reviewed repository update to the active instance:

```bash
python3 scripts/activate-mcp-iam-config.py --activate
```

The helper uses `kubectl` to validate the configuration, back up the active file and activate the update. Export and reconcile any existing Config Editor changes before applying a repository update.

> [!WARNING]
> This is a lab with seeded accounts and unsecured content profiles on its application routes. The inherited GitHub tool-policy demonstration trusts client-controlled `mcp-name`; omitted or mismatched headers can bypass tool restrictions. JWT authentication still applies. Offline JWT checks also mean logout/revocation does not immediately invalidate a token already issued.

## 📚 References

- [Airlock Microgateway Running Example](https://github.com/airlock/microgateway-running-example)
- [Microgateway documentation](https://docs.airlock.com/microgateway/latest/)
- [IAM documentation](https://docs.airlock.com/iam/latest/)
- [Source license](LICENSE). The JDBC driver retains its [upstream licensing](https://github.com/mariadb-corporation/mariadb-connector-j).

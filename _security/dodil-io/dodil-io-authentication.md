---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dodil-io-ignite-openapi-generated.yml
  format: yaml
  label: Dodil Ignite API
  slug: ignite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-ignite-openapi-generated.yml
- filename: dodil-io-scriptum-openapi-generated.yml
  format: yaml
  label: Dodil Scriptum API
  slug: scriptum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-scriptum-openapi-generated.yml
- filename: dodil-io-k3-openapi-generated.yml
  format: yaml
  label: Dodil DataK3 API
  slug: k3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-k3-openapi-generated.yml
- filename: dodil-io-k3-tables-openapi-generated.yml
  format: yaml
  label: Dodil DataK3 Tables API
  slug: k3-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-k3-tables-openapi-generated.yml
- filename: dodil-io-git-openapi-generated.yml
  format: yaml
  label: Dodil Git API
  slug: git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-git-openapi-generated.yml
- filename: dodil-io-registry-openapi-generated.yml
  format: yaml
  label: Dodil Registry API
  slug: registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-registry-openapi-generated.yml
- filename: dodil-io-appid-openapi-generated.yml
  format: yaml
  label: Dodil AppID API
  slug: appid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-appid-openapi-generated.yml
- filename: dodil-io-appid-issuer-openapi-generated.yml
  format: yaml
  label: Dodil AppID Issuer API
  slug: appid-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-appid-issuer-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Dodil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dodil declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Dodil
provider_slug: dodil-io
scheme_count: 6
schemes:
- description: 'Option A (recommended): issue a Dodil API key and send the dk_… token itself as the bearer value on every request — no exchange, no refresh. Covers the control-plane APIs and all DataK3 data wires, but not edge/worker endpoints such as direct Ignite invoke. The key can also be the password in Basic auth (username ignored), and its public half doubles as an S3 access key ID. Note the K3 control plane (api.data.dodil.io) verifies Bearer as a Keycloak JWT only.'
  format: dk_ API key
  issue: dodil auth apikey issue --name my-app --role k3.editor
  name: apiKey
  scheme: bearer
  type: http
- description: 'Option B: short-lived JWTs. POST grant_type=client_credentials with a Service Account client_id (ServiceAccountID) and client_secret; send the access_token as Authorization: Bearer <token>. Dodil IAM is OpenID Connect (Keycloak), realm dodil. A JWT works everywhere — control plane, data wires and edge.'
  flow: clientCredentials
  issuer: https://id.dodil.io/realms/dodil
  name: oauth2ClientCredentials
  token_url: https://id.dodil.io/realms/dodil/protocol/openid-connect/token
  type: oauth2
- description: dodil auth login opens a browser to log in with your user account (OAuth 2.0 device flow) — for humans on a workstation.
  flow: deviceCode
  name: deviceFlow
  source: https://docs.dodil.io/cli
  type: oauth2
- authorization_server: https://connect.dodil.io
  description: 'Hosted MCP server sign-in through Dodil Connect: OAuth 2.1 authorization_code + refresh_token, PKCE S256, client ID metadata documents, public clients (token_endpoint_auth_method none). Dynamic client registration is not accepted yet.'
  flow: authorizationCode
  name: mcpConnect
  pkce: S256
  source: https://docs.dodil.io/mcp/remote
  type: oauth2
- description: Git REST and Registry accept a dk_ org API key as the Basic-auth password (username ignored); docker login uses a dk_ key as the password.
  name: basic
  scheme: basic
  source: https://docs.dodil.io/git/api-reference
  type: http
- description: S3 byte-plane requests on the DataK3 object gateway can alternatively authenticate with SigV4.
  name: sigv4
  source: https://docs.dodil.io/k3/conventions
  type: aws-sigv4
slug: dodil-io-authentication
source_filename: dodil-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.dodil.io/iam/access-tokens\ndocs: https://docs.dodil.io/iam/access-tokens\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  format: dk_ API key\n  description: 'Option A (recommended): issue a Dodil API key and send the dk_… token\n    itself as the bearer value on every request — no exchange, no refresh. Covers\n    the control-plane APIs and all DataK3 data wires, but not edge/worker endpoints\n    such as direct Ignite invoke. The key can also be the password in Basic auth (username\n    ignored), and its public half doubles as an S3 access key ID. Note the K3 control\n    plane (api.data.dodil.io) verifies Bearer as a Keycloak JWT only.'\n  issue: dodil auth apikey issue --name my-app --role k3.editor\n- name: oauth2ClientCredentials\n  type: oauth2\n  flow: clientCredentials\n  token_url: https://id.dodil.io/realms/dodil/protocol/openid-connect/token\n  issuer: https://id.dodil.io/realms/dodil\n\
  \  description: 'Option B: short-lived JWTs. POST grant_type=client_credentials with\n    a Service Account client_id (ServiceAccountID) and client_secret; send the access_token\n    as Authorization: Bearer <token>. Dodil IAM is OpenID Connect (Keycloak), realm\n    dodil. A JWT works everywhere — control plane, data wires and edge.'\n- name: deviceFlow\n  type: oauth2\n  flow: deviceCode\n  description: dodil auth login opens a browser to log in with your user account (OAuth\n    2.0 device flow) — for humans on a workstation.\n  source: https://docs.dodil.io/cli\n- name: mcpConnect\n  type: oauth2\n  flow: authorizationCode\n  authorization_server: https://connect.dodil.io\n  pkce: S256\n  description: 'Hosted MCP server sign-in through Dodil Connect: OAuth 2.1 authorization_code\n    + refresh_token, PKCE S256, client ID metadata documents, public clients (token_endpoint_auth_method\n    none). Dynamic client registration is not accepted yet.'\n  source: https://docs.dodil.io/mcp/remote\n\
  - name: basic\n  type: http\n  scheme: basic\n  description: Git REST and Registry accept a dk_ org API key as the Basic-auth password\n    (username ignored); docker login uses a dk_ key as the password.\n  source: https://docs.dodil.io/git/api-reference\n- name: sigv4\n  type: aws-sigv4\n  description: S3 byte-plane requests on the DataK3 object gateway can alternatively\n    authenticate with SigV4.\n  source: https://docs.dodil.io/k3/conventions\nauthorization:\n  model: RBAC with optional resource scoping by Dodil Resource Number (DRN)\n  roles:\n  - k3.viewer\n  - k3.editor\n  - k3.admin\n  - registry.developer\n  - git.ci\n  - org.owner\n  - appid.admin\n  - appid.viewer\n  docs: https://docs.dodil.io/iam/roles_and_policies\nprobes:\n- url: https://api.dodil.io/v1/models\n  status: 401\n  note: 'Unauthenticated: missing Bearer token'\n- url: https://api.dodil.io/.well-known/oauth-protected-resource\n  status: 200\n  note: authorization_servers https://id.dodil.io/realms/dodil\n\
  - url: https://mcp.dodil.io/.well-known/oauth-protected-resource\n  status: 200\nrelated_docs:\n- https://docs.dodil.io/iam\n- https://docs.dodil.io/iam/access-tokens\n- https://docs.dodil.io/iam/service-accounts\n- https://docs.dodil.io/iam/roles_and_policies\n- https://docs.dodil.io/mcp/remote\n"
source_yaml_url: https://artifacts.apis.io/dodil-io/authentication/dodil-io-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Cloud Computing
- Serverless
- Database
- Vector Search
- Inference
- Workflows
- Version Control
- Container Registry
- Identity
- MCP
---

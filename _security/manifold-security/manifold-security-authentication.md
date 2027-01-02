---
anonymous_access: false
api_key_in: []
api_specs:
- filename: manifold-security-cost-api-openapi.yml
  format: yaml
  label: Manifold Security Cost API
  slug: manifold-security-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-cost-api-openapi.yml
- filename: manifold-security-devices-api-openapi.yml
  format: yaml
  label: Manifold Security Devices API
  slug: manifold-security-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-devices-api-openapi.yml
- filename: manifold-security-governance-api-openapi.yml
  format: yaml
  label: Manifold Security Governance API
  slug: manifold-security-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-governance-api-openapi.yml
- filename: manifold-security-threats-api-openapi.yml
  format: yaml
  label: Manifold Security Threats API
  slug: manifold-security-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-threats-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Manifold Security Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Manifold Security secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Manifold Security
provider_slug: manifold-security
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'OIDC client-credentials JWT, sent as `Authorization: Bearer <token>` on every

    request to `/api/management/v1/*`. The gateway rejects dashboard session

    cookies, so the Management API cannot be called from a browser session.

    '
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/manifold-security-openapi.yml
  type: http
- description: 'OAuth 2.0 client-credentials (M2M). Each operation names the scope it

    needs; authorisation is enforced at the gateway. Clients lacking a

    required scope receive 403 `Forbidden`. Tokens are JWTs valid for

    ~15 minutes and are NOT refreshable — mint a new one when it expires.

    `client_id` and `client_secret` are issued by a dashboard admin under

    Settings → Access → Credentials → OIDC clients; the secret is shown

    once at creation, scopes cannot be changed afterwards, and the secret

    cannot be rotated — create a new client if either must change.

    '
  flows:
  - extra_parameters:
    - description: selects the Management API as the token audience
      name: audience
      required: true
      value_template: https://<your-manifold-domain>/management/api
    - description: scopes the token to a tenant; shown in the Manifold dashboard
      name: organization
      required: true
      value_template: org_...
    flow: clientCredentials
    scopes: 7
    tokenUrl: https://auth.manifoldsecurity.io/oauth/token
    tokenUrl_template: https://<your-auth-domain>/oauth/token
  name: oauth2
  sources:
  - openapi/manifold-security-openapi.yml
  - https://github.com/manifold-security/terraform-provider-manifold
  type: oauth2
slug: manifold-security-authentication
source_filename: manifold-security-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/manifold-security-openapi.yml\n- https://docs.manifoldsecurity.io/api-reference/management-api\n- https://github.com/manifold-security/terraform-provider-manifold#authentication\n- https://auth.manifoldsecurity.io/.well-known/openid-configuration\ndocs: https://docs.manifoldsecurity.io/api-reference/management-api\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\n  identity_provider: auth0\n  token_lifetime: ~15 minutes\n  refreshable: false\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: |\n    OIDC client-credentials JWT, sent as `Authorization: Bearer <token>` on every\n    request to `/api/management/v1/*`. The gateway rejects dashboard session\n    cookies, so the Management API cannot be called from a browser session.\n  sources:\n  - openapi/manifold-security-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow:\
  \ clientCredentials\n    tokenUrl: https://auth.manifoldsecurity.io/oauth/token\n    tokenUrl_template: https://<your-auth-domain>/oauth/token\n    scopes: 7\n    extra_parameters:\n    - name: audience\n      required: true\n      value_template: https://<your-manifold-domain>/management/api\n      description: selects the Management API as the token audience\n    - name: organization\n      required: true\n      value_template: org_...\n      description: scopes the token to a tenant; shown in the Manifold dashboard\n  description: |\n    OAuth 2.0 client-credentials (M2M). Each operation names the scope it\n    needs; authorisation is enforced at the gateway. Clients lacking a\n    required scope receive 403 `Forbidden`. Tokens are JWTs valid for\n    ~15 minutes and are NOT refreshable — mint a new one when it expires.\n    `client_id` and `client_secret` are issued by a dashboard admin under\n    Settings → Access → Credentials → OIDC clients; the secret is shown\n    once at creation,\
  \ scopes cannot be changed afterwards, and the secret\n    cannot be rotated — create a new client if either must change.\n  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold\nidentity_provider:\n  vendor: Auth0\n  issuer: https://auth.manifoldsecurity.io/\n  token_endpoint: https://auth.manifoldsecurity.io/oauth/token\n  jwks_uri: https://auth.manifoldsecurity.io/.well-known/jwks.json\n  id_token_signing_alg_values_supported:\n  - HS256\n  - RS256\n  - PS256\n  evidence: https://auth.manifoldsecurity.io/.well-known/openid-configuration\nnotes: |\n  The spec's `tokenUrl` leaves the auth domain as a placeholder\n  (`https://<your-auth-domain>/oauth/token`), but the official\n  Terraform/OpenTofu provider defaults `MANIFOLD_AUTH_DOMAIN` to\n  `auth.manifoldsecurity.io`, and that host serves a live Auth0\n  OIDC discovery document.\n"
source_yaml_url: https://artifacts.apis.io/manifold-security/authentication/manifold-security-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- AI Agents
- AI Security
- Runtime Security
- Agent Governance
- MCP
- Cybersecurity
- Endpoint Security
- Enterprise Security
---

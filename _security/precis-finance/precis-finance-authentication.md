---
anonymous_access: false
api_key_in: []
api_specs:
- filename: precis-finance-openapi-generated.yml
  format: yaml
  label: Précis API
  slug: precis-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precis-finance/openapi/_ae-authored/precis-finance-openapi-generated.yml
auth_types: []
description: MCP clients authenticate to a remote server with OAuth 2.1 + PKCE and discover the sign‑in endpoint via RFC 9728
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Précis Authentication
name_suffix: Authentication
oauth_flows: []
overview: Précis declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Précis
provider_slug: precis-finance
scheme_count: 1
schemes:
- evidence: MCP clients authenticate to a remote server with OAuth 2.1 + PKCE and discover the sign‑in endpoint via RFC 9728
  flows:
  - authorization_code
  name: OIDC
  type: oauth2
slug: precis-finance-authentication
source_filename: precis-finance-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.precis.finance/deployment/oauth-keycloak/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.precis.finance/deployment/oauth-keycloak/\nsources:\n- https://docs.precis.finance/deployment/oauth-keycloak/\n- https://docs.precis.finance/operations/rotating-credentials/\n- https://docs.precis.finance/getting-started/concepts/\n- https://docs.precis.finance/getting-started/public-demo/\ndescription: MCP clients authenticate to a remote server with OAuth 2.1 + PKCE and discover the sign‑in endpoint via RFC 9728\nschemes:\n- type: oauth2\n  name: OIDC\n  evidence: MCP clients authenticate to a remote server with OAuth 2.1 + PKCE and discover the sign‑in endpoint via RFC 9728\n  flows:\n  - authorization_code\ndocs: https://docs.precis.finance/deployment/oauth-keycloak/\n"
source_yaml_url: https://artifacts.apis.io/precis-finance/authentication/precis-finance-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- FP&A
- Artificial Intelligence
- Analytics
- Platform
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: westkite-account-api-openapi.yml
  format: yaml
  label: West Kite Account API
  slug: westkite-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-account-api-openapi.yml
- filename: westkite-agent-api-openapi.yml
  format: yaml
  label: West Kite Agent API
  slug: westkite-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-agent-api-openapi.yml
- filename: westkite-find-api-openapi.yml
  format: yaml
  label: West Kite Find API
  slug: westkite-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-find-api-openapi.yml
- filename: westkite-meta-api-openapi.yml
  format: yaml
  label: West Kite Meta API
  slug: westkite-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-meta-api-openapi.yml
- filename: westkite-oauth-api-openapi.yml
  format: yaml
  label: West Kite OAuth API
  slug: westkite-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-oauth-api-openapi.yml
- filename: westkite-places-api-openapi.yml
  format: yaml
  label: West Kite Places API
  slug: westkite-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-places-api-openapi.yml
- filename: westkite-properties-api-openapi.yml
  format: yaml
  label: West Kite Properties API
  slug: westkite-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-properties-api-openapi.yml
- filename: westkite-public-api-openapi.yml
  format: yaml
  label: West Kite Public API
  slug: westkite-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-public-api-openapi.yml
- filename: westkite-research-api-openapi.yml
  format: yaml
  label: West Kite Research API
  slug: westkite-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-research-api-openapi.yml
auth_types: []
description: West Kite supports API key authentication via HTTP Bearer or X‑API‑Key headers, and OAuth2 device‑code flow.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: West Kite Authentication
name_suffix: Authentication
oauth_flows: []
overview: West Kite declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: West Kite
provider_slug: westkite
scheme_count: 3
schemes:
- evidence: 'curl https://api.westkite.com/v1/balance -H "Authorization: Bearer $WESTKITE_API_KEY "'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'X-API-Key: <key> works too, for clients that can’t set Authorization .'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'On success:

    ```json

    {"access_token":"...","token_type":"Bearer","expires_in":3600,"refresh_token":"...","scope":"wk:data:read ...","client_id":"wkc_..."}

    ```'
  flows:
  - device_code
  how_to_obtain: Obtain a claim token via the registration endpoint, then poll the token endpoint with grant_type=urn:workos:agent-auth:grant-type:claim (or the standard device_code grant) to receive an access token.
  name: West Kite OAuth (device code)
  scopes:
  - wk:data:read
  token_url: https://app.westkite.com/oauth/token
  type: oauth2
slug: westkite-authentication
source_filename: westkite-authentication.yml
source_heading: Authentication Profile
source_url: https://westkite.com/auth.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://westkite.com/auth.md\nsources:\n- https://westkite.com/auth.md\n- https://westkite.com/docs/api/authentication\n- https://app.westkite.com/auth.md\n- https://westkite.com/docs/reference/agent-signup-token\ndescription: West Kite supports API key authentication via HTTP Bearer or X‑API‑Key headers, and OAuth2 device‑code flow.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl https://api.westkite.com/v1/balance -H \"Authorization: Bearer $WESTKITE_API_KEY \"'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key\n  evidence: 'X-API-Key: <key> works too, for clients that can’t set Authorization .'\n  location: header\n  header: X-API-Key\n- type: oauth2\n  name: West Kite OAuth (device code)\n  evidence: 'On success:\n\n    ```json\n\n    {\"access_token\":\"...\",\"token_type\":\"Bearer\",\"expires_in\":3600,\"refresh_token\":\"...\"\
  ,\"scope\":\"wk:data:read ...\",\"client_id\":\"wkc_...\"}\n\n    ```'\n  flows:\n  - device_code\n  token_url: https://app.westkite.com/oauth/token\n  scopes:\n  - wk:data:read\n  how_to_obtain: Obtain a claim token via the registration endpoint, then poll the token endpoint with grant_type=urn:workos:agent-auth:grant-type:claim\n    (or the standard device_code grant) to receive an access token.\ndocs: https://westkite.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/westkite/authentication/westkite-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Real Estate
- Geospatial
- Data API
- Property
- Analytics
---

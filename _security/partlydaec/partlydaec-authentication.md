---
anonymous_access: false
api_key_in: []
api_specs:
- filename: partlydaec-businesses-api-openapi.yml
  format: yaml
  label: Partlydaec Businesses API
  slug: partlydaec-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-businesses-api-openapi.yml
- filename: partlydaec-integrations-api-openapi.yml
  format: yaml
  label: Partlydaec Integrations API
  slug: partlydaec-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-integrations-api-openapi.yml
- filename: partlydaec-jobs-api-openapi.yml
  format: yaml
  label: Partlydaec Jobs API
  slug: partlydaec-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-jobs-api-openapi.yml
- filename: partlydaec-procurements-api-openapi.yml
  format: yaml
  label: Partlydaec Procurements API
  slug: partlydaec-procurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-procurements-api-openapi.yml
- filename: partlydaec-sellables-api-openapi.yml
  format: yaml
  label: Partlydaec Sellables API
  slug: partlydaec-sellables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-sellables-api-openapi.yml
- filename: partlydaec-tier-1-api-openapi.yml
  format: yaml
  label: Partlydaec Tier 1 API
  slug: partlydaec-tier-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-tier-1-api-openapi.yml
- filename: partlydaec-uploads-api-openapi.yml
  format: yaml
  label: Partlydaec Uploads API
  slug: partlydaec-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-uploads-api-openapi.yml
- filename: partlydaec-work-providers-api-openapi.yml
  format: yaml
  label: Partlydaec Work Providers API
  slug: partlydaec-work-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-work-providers-api-openapi.yml
auth_types: []
description: Authentication for Partly integrations uses an OAuth 2.0 installation flow to obtain a long‑lived API key, which is then sent as a Bearer token in the Authorization header together with a Partly‑Integration‑ID header.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Partlydaec Authentication
name_suffix: Authentication
oauth_flows: []
overview: Partlydaec declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Partlydaec
provider_slug: partlydaec
scheme_count: 3
schemes:
- authorize_url: https://app.partly.com/auth/integration/authorize
  evidence: Redirect the user to Partly's authorization page to obtain their consent.
  flows:
  - authorization_code
  how_to_obtain: Obtain a Client ID and Client Secret from Partly, then redirect the user to the authorize URL with client_id, state, redirect_url, and scopes. After the user consents, Partly redirects back with an access code which is exchanged for an API key via the integrations.insert endpoint.
  name: Partly OAuth Install
  scopes:
  - repairer
  - supplier
  type: oauth2
- evidence: Pass the API key and integration ID as headers on all subsequent requests to the Integrations API.
  header: Authorization
  how_to_obtain: Exchange the access code (received from the OAuth redirect) for a long‑lived API key by calling https://integrations.partly.com/api/2026-09/integrations.insert with client_id, client_secret, and access_code.
  location: header
  name: API Key
  type: http-bearer
- evidence: Pass the API key and integration ID as headers on all subsequent requests to the Integrations API.
  header: Partly-Integration-ID
  how_to_obtain: Returned together with the API key in the response of integrations.insert.
  location: header
  name: Partly Integration ID
  type: http-header
slug: partlydaec-authentication
source_filename: partlydaec-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.partly.com/docs/guide/auth
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.partly.com/docs/guide/auth\nsources:\n- https://docs.partly.com/docs/guide/auth\n- https://docs.partly.com/docs/guide/getting_started\ndescription: Authentication for Partly integrations uses an OAuth 2.0 installation flow to obtain a long‑lived API key, which is then sent as\n  a Bearer token in the Authorization header together with a Partly‑Integration‑ID header.\nschemes:\n- type: oauth2\n  name: Partly OAuth Install\n  evidence: Redirect the user to Partly's authorization page to obtain their consent.\n  flows:\n  - authorization_code\n  authorize_url: https://app.partly.com/auth/integration/authorize\n  scopes:\n  - repairer\n  - supplier\n  how_to_obtain: Obtain a Client ID and Client Secret from Partly, then redirect the user to the authorize URL with client_id, state, redirect_url,\n    and scopes. After the user consents, Partly redirects back with an access\
  \ code which is exchanged for an API key via the integrations.insert\n    endpoint.\n- type: http-bearer\n  name: API Key\n  evidence: Pass the API key and integration ID as headers on all subsequent requests to the Integrations API.\n  location: header\n  header: Authorization\n  how_to_obtain: Exchange the access code (received from the OAuth redirect) for a long‑lived API key by calling https://integrations.partly.com/api/2026-09/integrations.insert\n    with client_id, client_secret, and access_code.\n- type: http-header\n  name: Partly Integration ID\n  evidence: Pass the API key and integration ID as headers on all subsequent requests to the Integrations API.\n  location: header\n  header: Partly-Integration-ID\n  how_to_obtain: Returned together with the API key in the response of integrations.insert.\ndocs: https://docs.partly.com/docs/guide/auth\n"
source_yaml_url: https://artifacts.apis.io/partlydaec/authentication/partlydaec-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Automotive
- Repair
- Data Infrastructure
- Frontier AI
---

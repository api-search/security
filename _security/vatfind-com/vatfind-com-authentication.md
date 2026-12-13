---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vatfind-com-checks-api-openapi.yml
  format: yaml
  label: VATFind Checks API
  slug: vatfind-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-checks-api-openapi.yml
- filename: vatfind-com-companies-api-openapi.yml
  format: yaml
  label: VATFind Companies API
  slug: vatfind-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-companies-api-openapi.yml
- filename: vatfind-com-countries-api-openapi.yml
  format: yaml
  label: VATFind Countries API
  slug: vatfind-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-countries-api-openapi.yml
- filename: vatfind-com-meta-api-openapi.yml
  format: yaml
  label: VATFind Meta API
  slug: vatfind-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-meta-api-openapi.yml
- filename: vatfind-com-monitoring-api-openapi.yml
  format: yaml
  label: VATFind Monitoring API
  slug: vatfind-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-monitoring-api-openapi.yml
- filename: vatfind-com-usage-api-openapi.yml
  format: yaml
  label: VATFind Usage API
  slug: vatfind-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatfind-com/openapi/vatfind-com-usage-api-openapi.yml
auth_types: []
description: VATFind uses authorization code flow with PKCE S256 and resource-bound bearer tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VATFind Authentication
name_suffix: Authentication
oauth_flows: []
overview: VATFind declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VATFind
provider_slug: vatfind-com
scheme_count: 1
schemes:
- evidence: VATFind uses authorization code flow with PKCE S256 and resource-bound bearer tokens.
  flows:
  - authorization_code
  how_to_obtain: Client discovers the connection, signs in via the VATFind sign‑in and consent screen, and receives a short‑lived token scoped to the workspace.
  name: OAuth2
  scopes:
  - checks:run
  - companies:search
  - checks:read
  - coverage:read
  - usage:read
  - monitoring:write
  - monitoring:read
  - monitoring:events
  type: oauth2
slug: vatfind-com-authentication
source_filename: vatfind-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vatfind.com/docs/mcp
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vatfind.com/docs/mcp\nsources:\n- https://vatfind.com/docs/mcp\n- https://vatfind.com/agents\n- https://vatfind.com/use-cases/supplier-onboarding-tax-id-checks\n- https://vatfind.com/use-cases/customer-onboarding-kyb\ndescription: VATFind uses authorization code flow with PKCE S256 and resource-bound bearer tokens.\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: VATFind uses authorization code flow with PKCE S256 and resource-bound bearer tokens.\n  flows:\n  - authorization_code\n  scopes:\n  - checks:run\n  - companies:search\n  - checks:read\n  - coverage:read\n  - usage:read\n  - monitoring:write\n  - monitoring:read\n  - monitoring:events\n  how_to_obtain: Client discovers the connection, signs in via the VATFind sign‑in and consent screen, and receives a short‑lived token scoped\n    to the workspace.\ndocs: https://vatfind.com/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/vatfind-com/authentication/vatfind-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- VAT
- Lookup
- Compliance
- Data
---

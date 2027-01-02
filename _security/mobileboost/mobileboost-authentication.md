---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mobileboost-audit-api-openapi.yml
  format: yaml
  label: MobileBoost Audit API
  slug: mobileboost-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-audit-api-openapi.yml
- filename: mobileboost-builds-api-openapi.yml
  format: yaml
  label: MobileBoost Builds API
  slug: mobileboost-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-builds-api-openapi.yml
- filename: mobileboost-runs-api-openapi.yml
  format: yaml
  label: MobileBoost Runs API
  slug: mobileboost-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-runs-api-openapi.yml
- filename: mobileboost-settings-api-openapi.yml
  format: yaml
  label: MobileBoost Settings API
  slug: mobileboost-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-settings-api-openapi.yml
- filename: mobileboost-tests-api-openapi.yml
  format: yaml
  label: MobileBoost Tests API
  slug: mobileboost-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-tests-api-openapi.yml
- filename: mobileboost-uploadbuild-api-openapi.yml
  format: yaml
  label: MobileBoost Upload Build API
  slug: mobileboost-uploadbuild-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-uploadbuild-api-openapi.yml
- filename: mobileboost-usage-api-openapi.yml
  format: yaml
  label: MobileBoost Usage API
  slug: mobileboost-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-usage-api-openapi.yml
auth_types: []
description: Authentication methods for MobileBoost API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MobileBoost Authentication
name_suffix: Authentication
oauth_flows: []
overview: MobileBoost declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MobileBoost
provider_slug: mobileboost
scheme_count: 1
schemes:
- evidence: Connecting uses OAuth 2.1 . You click connect in your client, a browser opens, you sign in and consent, and the client holds a token it can refresh.
  how_to_obtain: Use the client’s connect flow which opens a browser for sign‑in and consent, then the client receives a refreshable token.
  name: OAuth 2.1
  type: oauth2
slug: mobileboost-authentication
source_filename: mobileboost-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.mobileboost.io/ai-sdet/configuration/api-keys
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.mobileboost.io/ai-sdet/configuration/api-keys\nsources:\n- https://docs.mobileboost.io/ai-sdet/configuration/api-keys\n- https://docs.mobileboost.io/changelog/2026-04-16-api-keys\n- https://docs.mobileboost.io/changelog/2026-04-30-mcp-server-and-oauth\n- https://docs.mobileboost.io/changelog/2026-09-10-usage-by-api-key\ndescription: Authentication methods for MobileBoost API\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Connecting uses OAuth 2.1 . You click connect in your client, a browser opens, you sign in and consent, and the client holds a token\n    it can refresh.\n  how_to_obtain: Use the client’s connect flow which opens a browser for sign‑in and consent, then the client receives a refreshable token.\ndocs: https://docs.mobileboost.io/ai-sdet/configuration/api-keys\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/mobileboost/authentication/mobileboost-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Test Automation
- Mobile
- CI
- Software-as-a-Service
---

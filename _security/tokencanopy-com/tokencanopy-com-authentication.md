---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tokencanopy-com-artifacts-api-openapi.yml
  format: yaml
  label: Token Canopy Artifacts API
  slug: tokencanopy-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-artifacts-api-openapi.yml
- filename: tokencanopy-com-changes-api-openapi.yml
  format: yaml
  label: Token Canopy Changes API
  slug: tokencanopy-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-changes-api-openapi.yml
- filename: tokencanopy-com-discovery-api-openapi.yml
  format: yaml
  label: Token Canopy Discovery API
  slug: tokencanopy-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-discovery-api-openapi.yml
- filename: tokencanopy-com-downloads-api-openapi.yml
  format: yaml
  label: Token Canopy Downloads API
  slug: tokencanopy-com-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-downloads-api-openapi.yml
- filename: tokencanopy-com-drives-api-openapi.yml
  format: yaml
  label: Token Canopy Drives API
  slug: tokencanopy-com-drives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-drives-api-openapi.yml
- filename: tokencanopy-com-folders-api-openapi.yml
  format: yaml
  label: Token Canopy Folders API
  slug: tokencanopy-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-folders-api-openapi.yml
- filename: tokencanopy-com-grants-api-openapi.yml
  format: yaml
  label: Token Canopy Grants API
  slug: tokencanopy-com-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-grants-api-openapi.yml
- filename: tokencanopy-com-health-api-openapi.yml
  format: yaml
  label: Token Canopy Health API
  slug: tokencanopy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-health-api-openapi.yml
- filename: tokencanopy-com-navigation-api-openapi.yml
  format: yaml
  label: Token Canopy Navigation API
  slug: tokencanopy-com-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-navigation-api-openapi.yml
- filename: tokencanopy-com-search-api-openapi.yml
  format: yaml
  label: Token Canopy Search API
  slug: tokencanopy-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-search-api-openapi.yml
- filename: tokencanopy-com-shares-api-openapi.yml
  format: yaml
  label: Token Canopy Shares API
  slug: tokencanopy-com-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-shares-api-openapi.yml
- filename: tokencanopy-com-shares-redemption-api-openapi.yml
  format: yaml
  label: Token Canopy Shares Redemption API
  slug: tokencanopy-com-shares-redemption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-shares-redemption-api-openapi.yml
- filename: tokencanopy-com-sheets-api-openapi.yml
  format: yaml
  label: Token Canopy Sheets API
  slug: tokencanopy-com-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-sheets-api-openapi.yml
- filename: tokencanopy-com-uploads-api-openapi.yml
  format: yaml
  label: Token Canopy Uploads API
  slug: tokencanopy-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-uploads-api-openapi.yml
- filename: tokencanopy-com-versions-api-openapi.yml
  format: yaml
  label: Token Canopy Versions API
  slug: tokencanopy-com-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-versions-api-openapi.yml
- filename: tokencanopy-com-viewer-sessions-api-openapi.yml
  format: yaml
  label: Token Canopy Viewer Sessions API
  slug: tokencanopy-com-viewer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-viewer-sessions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Token Canopy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Token Canopy secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Token Canopy
provider_slug: tokencanopy-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'Hub-issued bearer token. Scopes: drives:*, content:*, sharing:*, changes:read, usage:read. See the OAuth-protected-resource discovery document (RFC 9728).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tokencanopy-com-openapi.json
  type: http
slug: tokencanopy-com-authentication
source_filename: tokencanopy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tokencanopy-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Hub-issued bearer token. Scopes: drives:*, content:*, sharing:*, changes:read,\n    usage:read. See the OAuth-protected-resource discovery document (RFC 9728).'\n  sources:\n  - openapi/tokencanopy-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tokencanopy-com/authentication/tokencanopy-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Collaboration
- Workspace
- Privacy
- Email
---

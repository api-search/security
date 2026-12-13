---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mentionsapi-com-ask-api-openapi.yml
  format: yaml
  label: MentionsAPI Ask API
  slug: mentionsapi-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-ask-api-openapi.yml
- filename: mentionsapi-com-billing-api-openapi.yml
  format: yaml
  label: MentionsAPI Billing API
  slug: mentionsapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-billing-api-openapi.yml
- filename: mentionsapi-com-check-api-openapi.yml
  format: yaml
  label: MentionsAPI Check API
  slug: mentionsapi-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-check-api-openapi.yml
- filename: mentionsapi-com-compare-api-openapi.yml
  format: yaml
  label: MentionsAPI Compare API
  slug: mentionsapi-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-compare-api-openapi.yml
- filename: mentionsapi-com-discover-api-openapi.yml
  format: yaml
  label: MentionsAPI Discover API
  slug: mentionsapi-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-discover-api-openapi.yml
- filename: mentionsapi-com-extract-brands-api-openapi.yml
  format: yaml
  label: MentionsAPI Extract Brands API
  slug: mentionsapi-com-extract-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-extract-brands-api-openapi.yml
- filename: mentionsapi-com-health-api-openapi.yml
  format: yaml
  label: MentionsAPI Health API
  slug: mentionsapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-health-api-openapi.yml
- filename: mentionsapi-com-keys-api-openapi.yml
  format: yaml
  label: MentionsAPI Keys API
  slug: mentionsapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-keys-api-openapi.yml
- filename: mentionsapi-com-mentions-api-openapi.yml
  format: yaml
  label: MentionsAPI Mentions API
  slug: mentionsapi-com-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-mentions-api-openapi.yml
- filename: mentionsapi-com-monitors-api-openapi.yml
  format: yaml
  label: MentionsAPI Monitors API
  slug: mentionsapi-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-monitors-api-openapi.yml
- filename: mentionsapi-com-usage-api-openapi.yml
  format: yaml
  label: MentionsAPI Usage API
  slug: mentionsapi-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-usage-api-openapi.yml
- filename: mentionsapi-com-watch-api-openapi.yml
  format: yaml
  label: MentionsAPI Watch API
  slug: mentionsapi-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-watch-api-openapi.yml
- filename: mentionsapi-com-webhooks-api-openapi.yml
  format: yaml
  label: MentionsAPI Webhooks API
  slug: mentionsapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for MentionsAPI
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MentionsAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: MentionsAPI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MentionsAPI
provider_slug: mentionsapi-com
scheme_count: 1
schemes:
- evidence: Every request carries a bearer token. Keys are minted in the dashboard, can be labeled, and can be revoked instantly.
  header: Authorization
  how_to_obtain: Create and manage keys from Dashboard → API Keys or via POST /v1/keys (session‑authenticated via your dashboard login). The plaintext token is returned once at creation time.
  location: header
  name: Bearer
  type: http-bearer
slug: mentionsapi-com-authentication
source_filename: mentionsapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://mentionsapi.com/docs/authentication
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mentionsapi.com/docs/authentication\nsources:\n- https://mentionsapi.com/docs/authentication\n- https://mentionsapi.com/docs/webhooks\n- https://mentionsapi.com/docs/quickstart\ndescription: Authentication schemes for MentionsAPI\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request carries a bearer token. Keys are minted in the dashboard, can be labeled, and can be revoked instantly.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage keys from Dashboard → API Keys or via POST /v1/keys (session‑authenticated via your dashboard login). The plaintext\n    token is returned once at creation time.\nnote: No OAuth2, API key in query/body, or other authentication schemes are documented.\ndocs: https://mentionsapi.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/mentionsapi-com/authentication/mentionsapi-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Brand Monitoring
- Search Visibility
- Developer Tools
---

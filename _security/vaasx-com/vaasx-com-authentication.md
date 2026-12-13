---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vaasx-com-ac-api-openapi.yml
  format: yaml
  label: VAAS-X Ac API
  slug: vaasx-com-ac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-ac-api-openapi.yml
- filename: vaasx-com-admin-api-openapi.yml
  format: yaml
  label: VAAS-X Admin API
  slug: vaasx-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-admin-api-openapi.yml
- filename: vaasx-com-agent-api-openapi.yml
  format: yaml
  label: VAAS-X Agent API
  slug: vaasx-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-agent-api-openapi.yml
- filename: vaasx-com-billing-api-openapi.yml
  format: yaml
  label: VAAS-X Billing API
  slug: vaasx-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-billing-api-openapi.yml
- filename: vaasx-com-devices-api-openapi.yml
  format: yaml
  label: VAAS-X Devices API
  slug: vaasx-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-devices-api-openapi.yml
- filename: vaasx-com-episode-api-openapi.yml
  format: yaml
  label: VAAS-X Episode API
  slug: vaasx-com-episode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-episode-api-openapi.yml
- filename: vaasx-com-episodes-api-openapi.yml
  format: yaml
  label: VAAS-X Episodes API
  slug: vaasx-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-episodes-api-openapi.yml
- filename: vaasx-com-free-signup-api-openapi.yml
  format: yaml
  label: VAAS-X Free Signup API
  slug: vaasx-com-free-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-free-signup-api-openapi.yml
- filename: vaasx-com-health-api-openapi.yml
  format: yaml
  label: VAAS-X Health API
  slug: vaasx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-health-api-openapi.yml
- filename: vaasx-com-ingest-api-openapi.yml
  format: yaml
  label: VAAS-X Ingest API
  slug: vaasx-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-ingest-api-openapi.yml
- filename: vaasx-com-internal-api-openapi.yml
  format: yaml
  label: VAAS-X Internal API
  slug: vaasx-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-internal-api-openapi.yml
- filename: vaasx-com-linked-api-openapi.yml
  format: yaml
  label: VAAS-X Linked API
  slug: vaasx-com-linked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-linked-api-openapi.yml
- filename: vaasx-com-me-api-openapi.yml
  format: yaml
  label: VAAS-X Me API
  slug: vaasx-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-me-api-openapi.yml
- filename: vaasx-com-neighbours-api-openapi.yml
  format: yaml
  label: VAAS-X Neighbours API
  slug: vaasx-com-neighbours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-neighbours-api-openapi.yml
- filename: vaasx-com-outcome-api-openapi.yml
  format: yaml
  label: VAAS-X Outcome API
  slug: vaasx-com-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-outcome-api-openapi.yml
- filename: vaasx-com-query-api-openapi.yml
  format: yaml
  label: VAAS-X Query API
  slug: vaasx-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-query-api-openapi.yml
- filename: vaasx-com-webhook-api-openapi.yml
  format: yaml
  label: VAAS-X Webhook API
  slug: vaasx-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-webhook-api-openapi.yml
auth_types: []
description: Authentication methods published on VAAS‑X pages
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VAAS-X Authentication
name_suffix: Authentication
oauth_flows: []
overview: VAAS-X declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VAAS-X
provider_slug: vaasx-com
scheme_count: 1
schemes:
- evidence: 'Keep your key private -- it authenticates every request as Authorization: Bearer <key> and is scoped to your account and tier.'
  header: Authorization
  how_to_obtain: Free self‑serve; enter your email on the pricing page and the key is emailed to you.
  location: header
  name: API Key
  type: http-bearer
slug: vaasx-com-authentication
source_filename: vaasx-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vaasx.com/pricing.html
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vaasx.com/pricing.html\nsources:\n- https://vaasx.com/pricing.html\n- https://vaasx.com/docs/getting-started.html\ndescription: Authentication methods published on VAAS‑X pages\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Keep your key private -- it authenticates every request as Authorization: Bearer <key> and is scoped to your account and tier.'\n  location: header\n  header: Authorization\n  how_to_obtain: Free self‑serve; enter your email on the pricing page and the key is emailed to you.\ndocs: https://vaasx.com/pricing.html\n"
source_yaml_url: https://artifacts.apis.io/vaasx-com/authentication/vaasx-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Memory
- Devices
- Platform
- Persistent
---

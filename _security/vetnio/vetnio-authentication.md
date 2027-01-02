---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vetnio-clients-api-openapi.yml
  format: yaml
  label: Vetnio Clients API
  slug: vetnio-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-clients-api-openapi.yml
- filename: vetnio-consultations-api-openapi.yml
  format: yaml
  label: Vetnio Consultations API
  slug: vetnio-consultations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-consultations-api-openapi.yml
- filename: vetnio-customer-content-api-openapi.yml
  format: yaml
  label: Vetnio Customer Content API
  slug: vetnio-customer-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-customer-content-api-openapi.yml
- filename: vetnio-data-export-api-openapi.yml
  format: yaml
  label: Vetnio Data Export API
  slug: vetnio-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-data-export-api-openapi.yml
- filename: vetnio-json-templates-api-openapi.yml
  format: yaml
  label: Vetnio JSON Templates API
  slug: vetnio-json-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-json-templates-api-openapi.yml
- filename: vetnio-link-api-openapi.yml
  format: yaml
  label: Vetnio Link API
  slug: vetnio-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-link-api-openapi.yml
- filename: vetnio-meta-api-openapi.yml
  format: yaml
  label: Vetnio Meta API
  slug: vetnio-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-meta-api-openapi.yml
- filename: vetnio-patients-api-openapi.yml
  format: yaml
  label: Vetnio Patients API
  slug: vetnio-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-patients-api-openapi.yml
- filename: vetnio-recordings-api-openapi.yml
  format: yaml
  label: Vetnio Recordings API
  slug: vetnio-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-recordings-api-openapi.yml
- filename: vetnio-records-api-openapi.yml
  format: yaml
  label: Vetnio Records API
  slug: vetnio-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-records-api-openapi.yml
- filename: vetnio-signed-url-api-openapi.yml
  format: yaml
  label: Vetnio Signed URL API
  slug: vetnio-signed-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-signed-url-api-openapi.yml
- filename: vetnio-templates-api-openapi.yml
  format: yaml
  label: Vetnio Templates API
  slug: vetnio-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-templates-api-openapi.yml
- filename: vetnio-transcriptions-api-openapi.yml
  format: yaml
  label: Vetnio Transcriptions API
  slug: vetnio-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-transcriptions-api-openapi.yml
- filename: vetnio-uploaded-files-api-openapi.yml
  format: yaml
  label: Vetnio Uploaded Files API
  slug: vetnio-uploaded-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-uploaded-files-api-openapi.yml
- filename: vetnio-user-api-openapi.yml
  format: yaml
  label: Vetnio User API
  slug: vetnio-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-user-api-openapi.yml
- filename: vetnio-vetmanager-api-openapi.yml
  format: yaml
  label: Vetnio Vetmanager API
  slug: vetnio-vetmanager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-vetmanager-api-openapi.yml
- filename: vetnio-vetsgpt-api-openapi.yml
  format: yaml
  label: Vetnio Vetsgpt API
  slug: vetnio-vetsgpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-vetsgpt-api-openapi.yml
- filename: vetnio-vettigo-api-openapi.yml
  format: yaml
  label: Vetnio Vettigo API
  slug: vetnio-vettigo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-vettigo-api-openapi.yml
- filename: vetnio-workspaces-api-openapi.yml
  format: yaml
  label: Vetnio Workspaces API
  slug: vetnio-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetnio/openapi/vetnio-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vetnio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vetnio secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vetnio
provider_slug: vetnio
scheme_count: 1
schemes:
- bearerFormat: API key
  description: 'A Vetnio API key (`sk_live_…`, `sk_org_…` or `sk_ws_…`) sent as `Authorization: Bearer <key>`. Personal keys stay valid until deleted; organization and clinic keys until revoked or expired, and a rotated one keeps working for up to 24 hours.'
  name: Authorization
  scheme: bearer
  sources:
  - openapi/vetnio-openapi.yml
  type: http
slug: vetnio-authentication
source_filename: vetnio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://vetnio.com/developers/authentication ; openapi/vetnio-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: Authorization\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: 'A Vetnio API key (`sk_live_…`, `sk_org_…` or `sk_ws_…`) sent as `Authorization: Bearer <key>`. Personal keys stay valid until deleted; organization and clinic keys until revoked or expired, and a rotated one keeps working for up to 24 hours.'\n  sources:\n  - openapi/vetnio-openapi.yml\ndocs: https://vetnio.com/developers/authentication\nkey_types:\n- name: Personal key\n  prefix: sk_live_\n  access: reads and writes, acts as the user\n  rate_limit: None per key\n  lifetime: Until you delete it\n  max: Up to 20 per user\n- name: Organization key\n  prefix: sk_org_\n  access: read only\n  rate_limit: 60 requests per minute, 10,000 per day\n  lifetime: Until revoked, or until an expiry date chosen at creation\n  max: Up\
  \ to 10 active per organization, organization and clinic keys together\n- name: Clinic key\n  prefix: sk_ws_\n  access: read only, one clinic\n  rate_limit: 60 requests per minute, 10,000 per day\n  lifetime: Until revoked, or until an expiry date chosen at creation\nrotation: a rotated organization or clinic key keeps working for up to 24 hours\nsession: If a request carries both a Vetnio sign-in session cookie and an Authorization header, the session is used and the header is ignored.\n"
source_yaml_url: https://artifacts.apis.io/vetnio/authentication/vetnio-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Veterinary
- Artificial Intelligence
- Medical Scribe
- Clinical Documentation
- Healthcare
- Speech-to-Text
- Practice Management
---

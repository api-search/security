---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xipfax-com-faxes-api-openapi.yml
  format: yaml
  label: XipHub Inc Faxes API
  slug: xipfax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-faxes-api-openapi.yml
- filename: xipfax-com-offices-api-openapi.yml
  format: yaml
  label: XipHub Inc Offices API
  slug: xipfax-com-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-offices-api-openapi.yml
- filename: xipfax-com-plan-api-openapi.yml
  format: yaml
  label: XipHub Inc Plan API
  slug: xipfax-com-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-plan-api-openapi.yml
- filename: xipfax-com-quote-api-openapi.yml
  format: yaml
  label: XipHub Inc Quote API
  slug: xipfax-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-quote-api-openapi.yml
- filename: xipfax-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhook endpoints API
  slug: xipfax-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhook-endpoints-api-openapi.yml
- filename: xipfax-com-webhooks-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhooks API
  slug: xipfax-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhooks-api-openapi.yml
- filename: xipfax-com-draft-api-openapi.yml
  format: yaml
  label: XipHub Inc Draft API
  slug: xipfax-com-draft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-draft-api-openapi.yml
auth_types: []
description: XipFax uses a bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: XipHub Inc Authentication
name_suffix: Authentication
oauth_flows: []
overview: XipHub Inc declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: XipHub Inc
provider_slug: xipfax-com
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer $XIPFAX_API_KEY"'
  header: Authorization
  how_to_obtain: Sign in to the developer console, open API keys and make a key.
  location: header
  name: Bearer
  type: http-bearer
slug: xipfax-com-authentication
source_filename: xipfax-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.xipfax.com/docs/guides/quickstart
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.xipfax.com/docs/guides/quickstart\nsources:\n- https://developer.xipfax.com/docs/guides/quickstart\n- https://developer.xipfax.com/docs/guides\ndescription: XipFax uses a bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '-H \"Authorization: Bearer $XIPFAX_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in to the developer console, open API keys and make a key.\ndocs: https://developer.xipfax.com/docs/guides/quickstart\n"
source_yaml_url: https://artifacts.apis.io/xipfax-com/authentication/xipfax-com-authentication.yml
summary_line: 1 scheme
tags:
- Fax
- Online Fax
- Document Delivery
- IRS Fax Numbers
- AI Assistant
---

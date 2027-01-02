---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: simbox-app-account-api-openapi.yml
  format: yaml
  label: SimBox Account API
  slug: simbox-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-account-api-openapi.yml
- filename: simbox-app-blacklist-api-openapi.yml
  format: yaml
  label: SimBox Blacklist API
  slug: simbox-app-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-blacklist-api-openapi.yml
- filename: simbox-app-campaigns-api-openapi.yml
  format: yaml
  label: SimBox Campaigns API
  slug: simbox-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-campaigns-api-openapi.yml
- filename: simbox-app-contacts-api-openapi.yml
  format: yaml
  label: SimBox Contacts API
  slug: simbox-app-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-contacts-api-openapi.yml
- filename: simbox-app-devices-api-openapi.yml
  format: yaml
  label: SimBox Devices API
  slug: simbox-app-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-devices-api-openapi.yml
- filename: simbox-app-events-api-openapi.yml
  format: yaml
  label: SimBox Events API
  slug: simbox-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-events-api-openapi.yml
- filename: simbox-app-messages-api-openapi.yml
  format: yaml
  label: SimBox Messages API
  slug: simbox-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-messages-api-openapi.yml
- filename: simbox-app-meta-api-openapi.yml
  format: yaml
  label: SimBox Meta API
  slug: simbox-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-meta-api-openapi.yml
- filename: simbox-app-templates-api-openapi.yml
  format: yaml
  label: SimBox Templates API
  slug: simbox-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-templates-api-openapi.yml
- filename: simbox-app-ussd-api-openapi.yml
  format: yaml
  label: SimBox USSD API
  slug: simbox-app-ussd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-ussd-api-openapi.yml
- filename: simbox-app-webhooks-api-openapi.yml
  format: yaml
  label: SimBox Webhooks API
  slug: simbox-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SimBox Authentication
name_suffix: Authentication
oauth_flows: []
overview: SimBox secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SimBox
provider_slug: simbox-app
scheme_count: 2
schemes:
- description: 'Your API key, as `Authorization: Bearer sboxk_live_…`. Keys are created in the panel and shown once. This is how every endpoint authenticates; `/sms/send` alone also accepts the key as `api_token`. No email and password, anywhere.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/simbox-app-openapi.json
  type: http
- description: Your API key as a query parameter, for a caller that cannot set a header. **Accepted by `/sms/send` and nowhere else**; on a POST it may be a body field instead. A key in a URL is written into access logs and browser history, so give it a key of its own.
  in: query
  name: apiToken
  parameter: api_token
  sources:
  - openapi/simbox-app-openapi.json
  type: apiKey
slug: simbox-app-authentication
source_filename: simbox-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/simbox-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key, as `Authorization: Bearer sboxk_live_…`. Keys are created in the\n    panel and shown once. This is how every endpoint authenticates; `/sms/send` alone also accepts\n    the key as `api_token`. No email and password, anywhere.'\n  sources:\n  - openapi/simbox-app-openapi.json\n- name: apiToken\n  type: apiKey\n  in: query\n  parameter: api_token\n  description: Your API key as a query parameter, for a caller that cannot set a header. **Accepted\n    by `/sms/send` and nowhere else**; on a POST it may be a body field instead. A key in a\n    URL is written into access logs and browser history, so give it a key of its own.\n  sources:\n  - openapi/simbox-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/simbox-app/authentication/simbox-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- SMS
- Android
- Gateways
- Messaging
---

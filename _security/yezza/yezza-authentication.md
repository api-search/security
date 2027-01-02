---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: yezza-appointments-api-openapi.yml
  format: yaml
  label: Yezza Appointments API
  slug: yezza-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-appointments-api-openapi.yml
- filename: yezza-custom-fields-api-openapi.yml
  format: yaml
  label: Yezza Custom fields API
  slug: yezza-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-custom-fields-api-openapi.yml
- filename: yezza-medications-api-openapi.yml
  format: yaml
  label: Yezza Medications API
  slug: yezza-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-medications-api-openapi.yml
- filename: yezza-patients-api-openapi.yml
  format: yaml
  label: Yezza Patients API
  slug: yezza-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-patients-api-openapi.yml
- filename: yezza-registrations-api-openapi.yml
  format: yaml
  label: Yezza Registrations API
  slug: yezza-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-registrations-api-openapi.yml
- filename: yezza-relationships-api-openapi.yml
  format: yaml
  label: Yezza Relationships API
  slug: yezza-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-relationships-api-openapi.yml
- filename: yezza-services-api-openapi.yml
  format: yaml
  label: Yezza Services API
  slug: yezza-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-services-api-openapi.yml
- filename: yezza-vital-signs-api-openapi.yml
  format: yaml
  label: Yezza Vital signs API
  slug: yezza-vital-signs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-vital-signs-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Yezza Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yezza secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Yezza
provider_slug: yezza
scheme_count: 1
schemes:
- description: 'Your clinic''s gateway API key: yzk_live_xxxxxxxx.<secret>'
  in: header
  issued_from: https://developer.yezza.com/
  key_format: yzk_live_xxxxxxxx.<secret>
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/yezza-openapi.yml
  - https://developer.yezza.com/v1/openapi.json
  type: apiKey
slug: yezza-authentication
source_filename: yezza-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.yezza.com/v1/openapi.json\ndocs: https://developer.yezza.com/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: 'Your clinic''s gateway API key: yzk_live_xxxxxxxx.<secret>'\n  key_format: yzk_live_xxxxxxxx.<secret>\n  issued_from: https://developer.yezza.com/\n  sources:\n  - openapi/yezza-openapi.yml\n  - https://developer.yezza.com/v1/openapi.json\nnotes:\n- 'Spec info: \"Authentication is a single header: X-Api-Key: yzk_live_xxxxxxxx.<secret> (from developer.yezza.com). You never pass a clinic id/slug or a Yezza user token - the gateway scopes every call to your key''s own clinic and calls Yezza on its behalf, once a clinic admin turns on Enable API access in the portal.\"'\n- Keys carry permissions (scopes) chosen at creation; see scopes/yezza-scopes.yml. The console supports key rotation and revocation.\n\
  - Only a yzk_live_ key prefix is published; no test-mode key prefix is documented.\n- 'Error responses: 401 \"Missing or invalid API key\"; 403 \"Insufficient scope, inactive subscription, or the clinic hasn''t authorized API access\".'\n"
source_yaml_url: https://artifacts.apis.io/yezza/authentication/yezza-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Healthcare
- Clinic Management
- Electronic Health Records
- Practice Management
- Software-as-a-Service
- Malaysia
- E-Invoicing
---

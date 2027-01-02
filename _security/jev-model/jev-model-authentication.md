---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Jev Model Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jev Model declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Jev Model
provider_slug: jev-model
scheme_count: 1
schemes:
- description: API key created in your account on jevmodel.net (https://jevmodel.net/settings/apikeys). Keys from the TypeSafe console belong to TypeSafe's own direct endpoint (https://api.typesafe.ai/v1/systemone) and do not work here, and keys from this site do not work there.
  header: 'Authorization: Bearer <API_KEY>'
  scheme: bearer
  type: http
slug: jev-model-authentication
source_filename: jev-model-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Jev Model authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://jevmodel.net/docs\ndocs: https://jevmodel.net/docs\nschemes:\n- type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <API_KEY>'\n  description: API key created in your account on jevmodel.net (https://jevmodel.net/settings/apikeys). Keys from the TypeSafe console belong to TypeSafe's own direct endpoint (https://api.typesafe.ai/v1/systemone) and do not work here, and keys from this site do not work there.\n"
source_yaml_url: https://artifacts.apis.io/jev-model/authentication/jev-model-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Decision-Making
- Free
- Classification
- Decision Models
---

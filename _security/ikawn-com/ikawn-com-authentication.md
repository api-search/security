---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ikawn-com-api-openapi.json
  format: json
  label: iKawn Mirror API API
  slug: ikawn-mirror-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ikawn-com/openapi/_original/ikawn-com-api-openapi.json
auth_types: []
description: Authentication for iKawn APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: iKawn Authentication
name_suffix: Authentication
oauth_flows: []
overview: iKawn declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: iKawn
provider_slug: ikawn-com
scheme_count: 1
schemes:
- evidence: 'curl https://api.ikawn.com/v1/sessions \  -H "Authorization: Bearer $IKAWN_API_KEY" \'
  header: Authorization
  how_to_obtain: Create an API key in the Platform dashboard and store it on your backend; the key is sent as a Bearer token in the Authorization header.
  location: header
  name: Bearer Token
  type: http-bearer
slug: ikawn-com-authentication
source_filename: ikawn-com-authentication.yml
source_heading: Authentication Profile
source_url: https://platform.ikawn.com/documentation/mobile#react-native-sdk
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://platform.ikawn.com/documentation/mobile#react-native-sdk\nsources:\n- https://platform.ikawn.com/documentation/mobile#react-native-sdk\n- https://platform.ikawn.com/documentation/mobile#flutter-sdk\n- https://platform.ikawn.com/documentation/quickstart.md\ndescription: Authentication for iKawn APIs\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'curl https://api.ikawn.com/v1/sessions \\  -H \"Authorization: Bearer $IKAWN_API_KEY\" \\'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Platform dashboard and store it on your backend; the key is sent as a Bearer token in the Authorization\n    header.\nnote: No OAuth2, apiKey, or other authentication schemes are documented on the referenced pages.\ndocs: https://platform.ikawn.com/documentation/mobile#react-native-sdk\n"
source_yaml_url: https://artifacts.apis.io/ikawn-com/authentication/ikawn-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Virtual Try-On
- SDK
- E-Commerce
---

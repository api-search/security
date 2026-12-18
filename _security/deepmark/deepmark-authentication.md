---
anonymous_access: false
api_key_in: []
api_specs:
- filename: deepmark-openapi-generated.yml
  format: yaml
  label: DeepMark Client API
  slug: deepmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepmark/openapi/_ae-authored/deepmark-openapi-generated.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DeepMark Authentication
name_suffix: Authentication
oauth_flows: []
overview: DeepMark secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DeepMark
provider_slug: deepmark
scheme_count: 1
schemes:
- description: 'Send your API key in this header with every request: X-Client-Api-Key: <your-api-key>'
  in: header
  name: apiKey
  parameter: X-Client-Api-Key
  sources:
  - openapi/_ae-authored/deepmark-openapi-generated.yml
  - https://www.deepmark.me/docs/api/key-guide
  type: apiKey
slug: deepmark-authentication
source_filename: deepmark-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.deepmark.me/docs/api/key-guide\ndocs: https://www.deepmark.me/docs/api/key-guide\nsummary:\n  types:\n  - apiKey\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Client-Api-Key\n  description: 'Send your API key in this header with every request: X-Client-Api-Key: <your-api-key>'\n  sources:\n  - openapi/_ae-authored/deepmark-openapi-generated.yml\n  - https://www.deepmark.me/docs/api/key-guide\nkey_management:\n  issuance: Sign in to the DeepMark web app (https://app.deepmark.me/), open API Key in the menu and click Generate API Key. No account yet? Contact us.\n  visibility: The key is shown only once, when you generate or regenerate it.\n  rotation: Regenerating a key immediately invalidates the previous one. Only one key is described per account.\n  scoping: GET /client/models lists the models your key can use; 403 \"Model not available for your organisation\" otherwise.\n  env_var_convention:\
  \ DEEPMARK_API_KEY (used by the docs examples)\noauth2: false\nbest_practices:\n- Call the API from your backend. Never put the key in browser or mobile app code, or in a public repository.\n- Keep the key in a secrets manager or an environment variable.\n- Rotate the key regularly.\n- Callbacks are not signed; never send your key to a URL that came in a callback.\nerrors:\n- status: 401\n  message: Missing client API key / Invalid client API key\n"
source_yaml_url: https://artifacts.apis.io/deepmark/authentication/deepmark-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Watermarking
- Artificial Intelligence
- Voice AI
- Audio
- Content Provenance
- Authentication
- Compliance
- Deepfake Detection
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vitalchat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vitalchat declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vitalchat
provider_slug: vitalchat
scheme_count: 1
schemes:
- credentials:
  - key
  - secret
  description: Each request (REST under {host}/integration/v1 and the wss://{host}/integration/events WebSocket) carries headers Consumer-ID (the client key), Counter (the client always sends 1), Signature-Type (sha256) and Signature = hex SHA-256 of the string secret + counter + JSON request body ("{}" when empty). Credentials are a key and secret issued per customer deployment.
  headers:
  - Consumer-ID
  - Counter
  - Signature-Type
  - Signature
  in: header
  name: hmac-signature
  type: apiKey
slug: vitalchat-authentication
source_filename: vitalchat-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/vitalchat/vitalchat-node/blob/master/client.js\ndocs: https://github.com/vitalchat/vitalchat-node#readme\nnote: No public auth documentation exists; the scheme is read from the official client source (node, python and dotnet clients all implement the same headers). Not probed — the host is per-customer and unpublished.\nschemes:\n- name: hmac-signature\n  type: apiKey\n  in: header\n  description: Each request (REST under {host}/integration/v1 and the wss://{host}/integration/events WebSocket) carries headers Consumer-ID (the client key), Counter (the client always sends 1), Signature-Type (sha256) and Signature = hex SHA-256 of the string secret + counter + JSON request body (\"{}\" when empty). Credentials are a key and secret issued per customer deployment.\n  headers: [Consumer-ID, Counter, Signature-Type, Signature]\n  credentials: [key, secret]\n"
source_yaml_url: https://artifacts.apis.io/vitalchat/authentication/vitalchat-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Virtual Nursing
- Telehealth
- Tele-ICU
- Virtual Sitter
- Hospitals
- Video
---

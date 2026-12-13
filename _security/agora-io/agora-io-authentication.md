---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agora-io-openapi-generated.yml
  format: yaml
  label: Agora API
  slug: agora-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora-io/openapi/_ae-authored/agora-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Agora Conversational AI REST API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Agora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agora declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Agora
provider_slug: agora-io
scheme_count: 2
schemes:
- evidence: 'Token authentication (recommended) : Generate a token with your App ID and App Certificate, and set Authorization: agora token="<your_token>" .'
  header: Authorization
  how_to_obtain: Generate a token on your server using your App ID and App Certificate.
  location: header
  name: Token authentication
  type: http-bearer
- evidence: 'Basic HTTP authentication : Generate a Base64-encoded credential from your customer ID and customer secret, and set Authorization: Basic <base64_credentials> .'
  header: Authorization
  how_to_obtain: Generate a Base64-encoded credential from your customer ID and customer secret.
  location: header
  name: Basic HTTP authentication
  type: http-basic
slug: agora-io-authentication
source_filename: agora-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.agora.io/en/api-reference/api-ref/conversational-ai/authentication#basic-http-authentication
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.agora.io/en/api-reference/api-ref/conversational-ai/authentication#basic-http-authentication\nsources:\n- https://docs.agora.io/en/api-reference/api-ref/conversational-ai/authentication#basic-http-authentication\n- https://docs.agora.io/en/realtime-media/rtc/build/authenticate-users/authentication-workflow\n- https://docs.agora.io/llms/realtime-media-setup-service-and-credentials.txt\n- https://docs.agora.io/en/introduction/console-setup\ndescription: Authentication methods for Agora Conversational AI REST API\nschemes:\n- type: http-bearer\n  name: Token authentication\n  evidence: 'Token authentication (recommended) : Generate a token with your App ID and App Certificate, and set Authorization: agora token=\"<your_token>\"\n    .'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a token on your server using your App ID and App Certificate.\n\
  - type: http-basic\n  name: Basic HTTP authentication\n  evidence: 'Basic HTTP authentication : Generate a Base64-encoded credential from your customer ID and customer secret, and set Authorization:\n    Basic <base64_credentials> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a Base64-encoded credential from your customer ID and customer secret.\nnote: No OAuth2 flows, API key, JWT, HMAC, or mTLS schemes are documented on the provided pages.\ndocs: https://docs.agora.io/en/api-reference/api-ref/conversational-ai/authentication#basic-http-authentication\n"
source_yaml_url: https://artifacts.apis.io/agora-io/authentication/agora-io-authentication.yml
summary_line: 2 schemes
tags:
- Real-Time Engagement
- Voice
- Video
- Signaling
- Conversational AI
- Streaming
- Chat
- Cloud Recording
- WebRTC
- Communications Platform
- Real-Time
---

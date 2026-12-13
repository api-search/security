---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spire-maritime.postman_collection.json
  format: json
  label: Spire Maritime Vessels API
  slug: spire-maritime-vessels-api
  spec_type: Postman
  url: https://artifacts.apis.io/spire-maritime/collections/spire-maritime.postman_collection.json
- filename: spire-maritime-openapi-generated.yml
  format: yaml
  label: Spire Maritime API
  slug: spire-maritime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spire-maritime/openapi/_ae-authored/spire-maritime-openapi-generated.yml
auth_types:
- http
- token
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Spire Maritime Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spire Maritime secures its APIs with http and token across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Spire Maritime
provider_slug: spire-maritime
scheme_count: 2
schemes:
- bearerFormat: token
  headerName: Authorization
  in: header
  name: bearer_token
  note: 'GraphQL requests to https://api.spire.com/graphql carry an ''Authorization: Bearer <token>'' header. Tokens are issued to contract customers (enterprise / contact-sales).'
  scheme: bearer
  sources:
  - https://documentation.spire.com/maritime-2-0/
  - https://github.com/spireglobal/maritime/blob/main/spire-graphql-postman-collection.json
  type: http
- in: stream
  name: tcp_stream_token
  note: The raw TCP AIS stream (streamingv2.ais.spire.com:56784) authenticates by sending the authorization token on the socket after connecting; the same account token authorizes both GraphQL and the TCP stream. This is NOT an HTTP Authorization header - it is an application-layer token exchange over the TCP socket.
  scheme: token
  sources:
  - https://documentation.spire.com/tcp-stream-v2/using-the-tcp-stream/
  type: token
slug: spire-maritime-authentication
source_filename: spire-maritime-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-12'\nmethod: searched\nsource: https://documentation.spire.com/maritime-2-0/\nsummary:\n  types:\n  - http\n  - token\nschemes:\n- name: bearer_token\n  type: http\n  scheme: bearer\n  bearerFormat: token\n  in: header\n  headerName: Authorization\n  note: >-\n    GraphQL requests to https://api.spire.com/graphql carry an\n    'Authorization: Bearer <token>' header. Tokens are issued to\n    contract customers (enterprise / contact-sales).\n  sources:\n  - https://documentation.spire.com/maritime-2-0/\n  - https://github.com/spireglobal/maritime/blob/main/spire-graphql-postman-collection.json\n- name: tcp_stream_token\n  type: token\n  scheme: token\n  in: stream\n  note: >-\n    The raw TCP AIS stream (streamingv2.ais.spire.com:56784) authenticates by\n    sending the authorization token on the socket after connecting; the same\n    account token authorizes both GraphQL and the TCP stream. This is NOT an\n    HTTP Authorization header - it is an application-layer\
  \ token exchange over\n    the TCP socket.\n  sources:\n  - https://documentation.spire.com/tcp-stream-v2/using-the-tcp-stream/\n"
source_yaml_url: https://artifacts.apis.io/spire-maritime/authentication/spire-maritime-authentication.yml
summary_line: http/token · 2 schemes
tags:
- Vessel Tracking
- AIS
- Maritime
- Satellite AIS
- Ship Tracking
- Real-Time Data
- Maritime Data
- Predicted ETA
- Port Events
- Location
- GraphQL
---

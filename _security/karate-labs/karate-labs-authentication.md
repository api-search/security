---
anonymous_access: false
api_key_in: []
api_specs:
- filename: karate-labs-openapi-generated.yml
  format: yaml
  label: Karate Labs API
  slug: karate-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karate-labs/openapi/_ae-authored/karate-labs-openapi-generated.yml
auth_types: []
description: Authentication schemes supported by Karate Labs as documented
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Karate Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Karate Labs declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Karate Labs
provider_slug: karate-labs
scheme_count: 6
schemes:
- evidence: Implement HTTP Basic Authentication using base64-encoded credentials in the Authorization header.
  header: Authorization
  how_to_obtain: 'configure auth = { type: ''basic'', username: ''admin'', password: ''secret'' }'
  location: header
  name: Basic Authentication
  type: http-basic
- evidence: Use bearer tokens for modern API authentication by adding the token to the Authorization header.
  header: Authorization
  how_to_obtain: 'configure auth = { type: ''bearer'', token: ''#(accessToken)'' }'
  location: header
  name: Bearer Token
  type: http-bearer
- evidence: Pass API keys via headers or query parameters depending on the API specification.
  header: X-API-Key
  how_to_obtain: header X-API-Key = apiKey
  location: header
  name: API Key Authentication
  type: apiKey
- evidence: 'Karate signs a JSON Web Token from payload and sends it as Authorization: Bearer <token> .'
  header: Authorization
  how_to_obtain: 'configure auth = { type: ''jwt'', algorithm: ''HS256'', secret: ''your-256-bit-secret'', payload: { ... } }'
  location: header
  name: JWT
  type: jwt
- evidence: Karate answers the server's 401 Digest challenge (qop auth , MD5 or SHA-256).
  header: Authorization
  how_to_obtain: 'configure auth = { type: ''digest'', username: ''alice'', password: ''#(alicePassword)'' }'
  location: header
  name: Digest
  type: other
- evidence: 'type: ''aws'' signs each request with SigV4 just before it is sent, over the final method, path, query, headers and body.'
  header: Authorization
  how_to_obtain: 'configure auth = { type: ''aws'', accessKey: ''#(awsAccessKey)'', secretKey: ''#(awsSecretKey)'', region: ''us-east-1'', service: ''execute-api'' }'
  location: header
  name: AWS Signature Version 4
  type: other
slug: karate-labs-authentication
source_filename: karate-labs-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.karatelabs.io/xplorer/oauth/
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.karatelabs.io/xplorer/oauth/\nsources:\n- https://docs.karatelabs.io/xplorer/oauth/\n- https://docs.karatelabs.io/http-requests/headers-auth/\n- https://docs.karatelabs.io/http-requests/request-signing/\n- https://docs.karatelabs.io/agent/quick-start/\ndescription: Authentication schemes supported by Karate Labs as documented\nschemes:\n- type: http-basic\n  name: Basic Authentication\n  evidence: Implement HTTP Basic Authentication using base64-encoded credentials in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: 'configure auth = { type: ''basic'', username: ''admin'', password: ''secret'' }'\n- type: http-bearer\n  name: Bearer Token\n  evidence: Use bearer tokens for modern API authentication by adding the token to the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: 'configure auth =\
  \ { type: ''bearer'', token: ''#(accessToken)'' }'\n- type: apiKey\n  name: API Key Authentication\n  evidence: Pass API keys via headers or query parameters depending on the API specification.\n  location: header\n  header: X-API-Key\n  how_to_obtain: header X-API-Key = apiKey\n- type: jwt\n  name: JWT\n  evidence: 'Karate signs a JSON Web Token from payload and sends it as Authorization: Bearer <token> .'\n  location: header\n  header: Authorization\n  how_to_obtain: 'configure auth = { type: ''jwt'', algorithm: ''HS256'', secret: ''your-256-bit-secret'', payload: { ... } }'\n- type: other\n  name: Digest\n  evidence: Karate answers the server's 401 Digest challenge (qop auth , MD5 or SHA-256).\n  location: header\n  header: Authorization\n  how_to_obtain: 'configure auth = { type: ''digest'', username: ''alice'', password: ''#(alicePassword)'' }'\n- type: other\n  name: AWS Signature Version 4\n  evidence: 'type: ''aws'' signs each request with SigV4 just before it is sent, over the\
  \ final method, path, query, headers and body.'\n  location: header\n  header: Authorization\n  how_to_obtain: 'configure auth = { type: ''aws'', accessKey: ''#(awsAccessKey)'', secretKey: ''#(awsSecretKey)'', region: ''us-east-1'', service:\n    ''execute-api'' }'\ndocs: https://docs.karatelabs.io/xplorer/oauth/\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/karate-labs/authentication/karate-labs-authentication.yml
summary_line: 6 schemes
tags:
- Company
- API Testing
- Automation
- Open Source
- Enterprise
- Artificial Intelligence
---

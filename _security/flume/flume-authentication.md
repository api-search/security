---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flume Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flume declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flume
provider_slug: flume
scheme_count: 1
schemes:
- description: The developer page's samples pass api_key="YOUR_API_KEY" / apiKey "YOUR_API_KEY" to the OpenAI client with base URL https://api.flumefabric.com/v1. Flume does not document how the key is transmitted; the OpenAI client libraries send it as an Authorization Bearer token. Keys are issued through the early-access waitlist; no key-management docs are published.
  header: Authorization
  in: header
  name: API key
  transmission_documented: false
  type: apiKey
slug: flume-authentication
source_filename: flume-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.flumefabric.com/developers\ndocs: https://www.flumefabric.com/developers\nschemes:\n- type: apiKey\n  name: API key\n  description: The developer page's samples pass api_key=\"YOUR_API_KEY\" / apiKey \"YOUR_API_KEY\" to the OpenAI client with base URL\n    https://api.flumefabric.com/v1. Flume does not document how the key is transmitted; the OpenAI client libraries send it as an\n    Authorization Bearer token. Keys are issued through the early-access waitlist; no key-management docs are published.\n  in: header\n  header: Authorization\n  transmission_documented: false\nnote: No OAuth, scopes or other schemes are documented. The pre-flight auth topic page (developer.vanta.com) is Vanta's documentation\n  (Flume's trust-center vendor), not Flume's, and was not used.\n"
source_yaml_url: https://artifacts.apis.io/flume/authentication/flume-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Inference
- GPU Cloud
- Bare Metal
- Edge Computing
- Infrastructure
- Real Estate
---

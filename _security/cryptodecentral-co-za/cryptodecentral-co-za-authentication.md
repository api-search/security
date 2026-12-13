---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cryptodecentral-co-za-discovery-api-openapi.yml
  format: yaml
  label: CryptoDecentral Discovery API
  slug: cryptodecentral-co-za-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-discovery-api-openapi.yml
- filename: cryptodecentral-co-za-meta-api-openapi.yml
  format: yaml
  label: CryptoDecentral Meta API
  slug: cryptodecentral-co-za-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-meta-api-openapi.yml
- filename: cryptodecentral-co-za-content-api-openapi.yml
  format: yaml
  label: CryptoDecentral Content API
  slug: cryptodecentral-co-za-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-content-api-openapi.yml
- filename: cryptodecentral-co-za-directory-api-openapi.yml
  format: yaml
  label: CryptoDecentral Directory API
  slug: cryptodecentral-co-za-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-directory-api-openapi.yml
auth_types: []
description: Authentication schemes for CryptoDecentral vLLM server
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CryptoDecentral Authentication
name_suffix: Authentication
oauth_flows: []
overview: CryptoDecentral declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CryptoDecentral
provider_slug: cryptodecentral-co-za
scheme_count: 1
schemes:
- evidence: vLLM offers --api-key (or the VLLM_API_KEY environment variable). The authentication middleware compares a Bearer token, and it applies only to paths that start with /v1 , /v2 , /inference or /cohere .
  header: Authorization
  how_to_obtain: Set via the --api-key command‑line option or the VLLM_API_KEY environment variable.
  location: header
  name: API Key
  type: http-bearer
slug: cryptodecentral-co-za-authentication
source_filename: cryptodecentral-co-za-authentication.yml
source_heading: Authentication Profile
source_url: https://cryptodecentral.co.za/notes/an-api-key-is-not-a-perimeter-vllm
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://cryptodecentral.co.za/notes/an-api-key-is-not-a-perimeter-vllm\nsources:\n- https://cryptodecentral.co.za/notes/an-api-key-is-not-a-perimeter-vllm\n- https://cryptodecentral.co.za/notes/nostrbook-mcp-read-only-signing-line\n- https://cryptodecentral.co.za/notes/nostr-nip42-auth-challenge-response\n- https://cryptodecentral.co.za/notes/self-custody-psbt-airgapped-signing\ndescription: Authentication schemes for CryptoDecentral vLLM server\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: vLLM offers --api-key (or the VLLM_API_KEY environment variable). The authentication middleware compares a Bearer token, and it applies\n    only to paths that start with /v1 , /v2 , /inference or /cohere .\n  location: header\n  header: Authorization\n  how_to_obtain: Set via the --api-key command‑line option or the VLLM_API_KEY environment variable.\nnote: No other authentication\
  \ methods (OAuth2, apiKey, http-basic, etc.) are documented on the provided pages.\ndocs: https://cryptodecentral.co.za/notes/an-api-key-is-not-a-perimeter-vllm\n"
source_yaml_url: https://artifacts.apis.io/cryptodecentral-co-za/authentication/cryptodecentral-co-za-authentication.yml
summary_line: 1 scheme
tags:
- Cryptocurrency
- Decentralization
- Privacy
- Education
- Sovereign Internet
---

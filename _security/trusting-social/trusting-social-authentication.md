---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trusting-social-openapi-generated.yml
  format: yaml
  label: TrustVision eKYC Platform API
  slug: trusting-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusting-social/openapi/_ae-authored/trusting-social-openapi-generated.yml
auth_types: []
description: Authentication mechanisms published by Trusting Social
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Trusting Social Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trusting Social declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Trusting Social
provider_slug: trusting-social
scheme_count: 2
schemes:
- evidence: We use HMAC authentication which has been widely used by Amazon and Google to grant access to many of their APIs.
  header: Authorization
  how_to_obtain: Access Key ID and Access Key Secret are provided by TrustVision before integration.
  location: header
  name: HMAC
  type: hmac
- evidence: We use AES encryption to encrypt user identity of client and send it to eKYC Platform.
  how_to_obtain: TrustVision provides an AES‑256 key, IV and client_code pair for each customer.
  location: query
  name: AES‑256 CBC token
  type: other
slug: trusting-social-authentication
source_filename: trusting-social-authentication.yml
source_heading: Authentication Profile
source_url: https://ekyc.trustingsocial.com/ekyc-core/authentication-mechanism/index.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ekyc.trustingsocial.com/ekyc-core/authentication-mechanism/index.md\nsources:\n- https://ekyc.trustingsocial.com/ekyc-core/authentication-mechanism/index.md\n- https://ekyc.trustingsocial.com/product-guidelines/ekyc-platform/authentication/\n- https://ekyc.trustingsocial.com/product-guidelines/face-authentication/\n- https://ekyc.trustingsocial.com/api-docs/face-authentication-api/integration-scenarios/\ndescription: Authentication mechanisms published by Trusting Social\nschemes:\n- type: hmac\n  name: HMAC\n  evidence: We use HMAC authentication which has been widely used by Amazon and Google to grant access to many of their APIs.\n  location: header\n  header: Authorization\n  how_to_obtain: Access Key ID and Access Key Secret are provided by TrustVision before integration.\n- type: other\n  name: AES‑256 CBC token\n  evidence: We use AES encryption to encrypt user identity\
  \ of client and send it to eKYC Platform.\n  location: query\n  how_to_obtain: TrustVision provides an AES‑256 key, IV and client_code pair for each customer.\ndocs: https://ekyc.trustingsocial.com/ekyc-core/authentication-mechanism/index.md\n"
source_yaml_url: https://artifacts.apis.io/trusting-social/authentication/trusting-social-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fintech
- Credit Scoring
- Identity Verification
- eKYC
- Fraud Prevention
- Artificial Intelligence
- Lending
---

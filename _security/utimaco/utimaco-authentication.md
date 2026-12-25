---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Utimaco Authentication
name_suffix: Authentication
oauth_flows: []
overview: Utimaco declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Utimaco
provider_slug: utimaco
scheme_count: 1
schemes:
- applies_to: utimaco:rest-cryptography-api
  evidence: All communication is secured via mutual TLS (mTLS) and follows the OpenAPI 3.0.3 specification
  name: RCAPI mTLS
  type: mutualTLS
slug: utimaco-authentication
source_filename: utimaco-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://utimaco.com/news/blog-posts/bridging-gap-how-utimacos-rcapi-revolutionized-cryptography-cloud-era\nsummary: 'The REST Cryptography API (RCAPI) for u.trust GP HSMs is secured with mutual TLS: \"All communication is secured via mutual TLS (mTLS) and follows the OpenAPI 3.0.3 specification.\" Utimaco also describes it as an HTTP interface \"over the secure TLS 1.3 protocol\". Aside from transport auth, HSM user sessions are managed by the API. The native library APIs (PKCS#11, CXI, JCE, CNG) use HSM user authentication documented in the GP HSM manuals. No public OpenAPI was found to derive schemes from.'\ndocs: https://utimaco.com/news/blog-posts/rest-api-communication-explained\nschemes:\n- type: mutualTLS\n  name: RCAPI mTLS\n  applies_to: utimaco:rest-cryptography-api\n  evidence: All communication is secured via mutual TLS (mTLS) and follows the OpenAPI 3.0.3 specification\nsee_also:\n- https://utimaco.com/news/blog-posts/bridging-gap-how-utimacos-rcapi-revolutionized-cryptography-cloud-era\n"
source_yaml_url: https://artifacts.apis.io/utimaco/authentication/utimaco-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cybersecurity
- Hardware Security Modules
- Key Management
- Encryption
- Post-Quantum Cryptography
- Payments Security
---

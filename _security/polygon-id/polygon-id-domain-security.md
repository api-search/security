---
api_specs:
- filename: polygon-id-agent-api-openapi.yml
  format: yaml
  label: Polygon ID Agent API
  slug: polygon-id-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-agent-api-openapi.yml
- filename: polygon-id-auth-api-openapi.yml
  format: yaml
  label: Polygon ID Auth API
  slug: polygon-id-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-auth-api-openapi.yml
- filename: polygon-id-config-api-openapi.yml
  format: yaml
  label: Polygon ID Config API
  slug: polygon-id-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-config-api-openapi.yml
- filename: polygon-id-connection-api-openapi.yml
  format: yaml
  label: Polygon ID Connection API
  slug: polygon-id-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-connection-api-openapi.yml
- filename: polygon-id-credentials-api-openapi.yml
  format: yaml
  label: Polygon ID Credentials API
  slug: polygon-id-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-credentials-api-openapi.yml
- filename: polygon-id-display-methods-api-openapi.yml
  format: yaml
  label: Polygon ID Display Methods API
  slug: polygon-id-display-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-display-methods-api-openapi.yml
- filename: polygon-id-identity-api-openapi.yml
  format: yaml
  label: Polygon ID Identity API
  slug: polygon-id-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-identity-api-openapi.yml
- filename: polygon-id-internal-api-openapi.yml
  format: yaml
  label: Polygon ID Internal API
  slug: polygon-id-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-internal-api-openapi.yml
- filename: polygon-id-key-management-api-openapi.yml
  format: yaml
  label: Polygon ID Key Management API
  slug: polygon-id-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-key-management-api-openapi.yml
- filename: polygon-id-links-api-openapi.yml
  format: yaml
  label: Polygon ID Links API
  slug: polygon-id-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-links-api-openapi.yml
- filename: polygon-id-payment-api-openapi.yml
  format: yaml
  label: Polygon ID Payment API
  slug: polygon-id-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-payment-api-openapi.yml
- filename: polygon-id-public-api-openapi.yml
  format: yaml
  label: Polygon ID Public API
  slug: polygon-id-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-public-api-openapi.yml
- filename: polygon-id-qr-store-api-openapi.yml
  format: yaml
  label: Polygon ID QR Store API
  slug: polygon-id-qr-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-qr-store-api-openapi.yml
- filename: polygon-id-schemas-api-openapi.yml
  format: yaml
  label: Polygon ID Schemas API
  slug: polygon-id-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-id/openapi/polygon-id-schemas-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: privado.id
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Jun  8 01:19:55 2027 GMT
  host: www.privado.id
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 14:51:28 2027 GMT
  host: docs.privado.id
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 14:51:28 2027 GMT
  host: tools.privado.id
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Polygon ID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polygon ID, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Polygon ID
provider_slug: polygon-id
slug: polygon-id-domain-security
source_filename: polygon-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.privado.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 01:19:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.privado.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:51:28 2027 GMT\n  hsts: false\n- host: tools.privado.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:51:28 2027 GMT\n  hsts: false\ndomains:\n- domain: privado.id\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n\
  \  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polygon-id/security/polygon-id-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity
- Verifiable Credentials
- Zero-Knowledge Proofs
- Self-Sovereign Identity
- Decentralized Identity
- Blockchain
- Web3
- KYC
---

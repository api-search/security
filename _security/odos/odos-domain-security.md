---
api_specs:
- filename: odos-information-api-openapi.yml
  format: yaml
  label: Odos Information API
  slug: odos-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odos/openapi/odos-information-api-openapi.yml
- filename: odos-pricing-api-openapi.yml
  format: yaml
  label: Odos Pricing API
  slug: odos-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odos/openapi/odos-pricing-api-openapi.yml
- filename: odos-smart-order-routing-api-openapi.yml
  format: yaml
  label: Odos Smart Order Routing API
  slug: odos-smart-order-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odos/openapi/odos-smart-order-routing-api-openapi.yml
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
  dnssec_validated: true
  domain: odos.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 26 14:33:51 2027 GMT
  host: www.odos.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 19:07:47 2027 GMT
  host: enterprise.odos.xyz
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 19:07:47 2027 GMT
  host: docs.odos.xyz
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Odos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Odos, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Odos
provider_slug: odos
slug: odos-domain-security
source_filename: odos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.odos.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 14:33:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: enterprise.odos.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:07:47 2027 GMT\n  hsts: null\n- host: docs.odos.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:07:47 2027 GMT\n  hsts: null\ndomains:\n- domain: odos.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n\
  \  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odos/security/odos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Decentralized Exchange
- Aggregator
- DeFi
- Token Swaps
- Liquidity
- Routing
- Blockchain
- EVM
- Web3
---

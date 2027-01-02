---
api_specs:
- filename: korbit-websocket-asyncapi.yml
  format: yaml
  label: Korbit Open API v2 WebSocket
  slug: korbit-open-api-v2-websocket
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/korbit/asyncapi/korbit-websocket-asyncapi.yml
- filename: korbit-asset-api-openapi.yml
  format: yaml
  label: Korbit Asset API
  slug: korbit-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korbit/openapi/korbit-asset-api-openapi.yml
- filename: korbit-deposit-crypto-api-openapi.yml
  format: yaml
  label: Korbit Deposit (Crypto) API
  slug: korbit-deposit-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korbit/openapi/korbit-deposit-crypto-api-openapi.yml
- filename: korbit-deposit-withdrawal-krw-api-openapi.yml
  format: yaml
  label: Korbit Deposit/Withdrawal (KRW) API
  slug: korbit-deposit-withdrawal-krw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korbit/openapi/korbit-deposit-withdrawal-krw-api-openapi.yml
- filename: korbit-other-api-openapi.yml
  format: yaml
  label: Korbit Other API
  slug: korbit-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korbit/openapi/korbit-other-api-openapi.yml
- filename: korbit-quotation-api-openapi.yml
  format: yaml
  label: Korbit Quotation API
  slug: korbit-quotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korbit/openapi/korbit-quotation-api-openapi.yml
- filename: korbit-trading-api-openapi.yml
  format: yaml
  label: Korbit Trading API
  slug: korbit-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korbit/openapi/korbit-trading-api-openapi.yml
- filename: korbit-withdrawal-crypto-api-openapi.yml
  format: yaml
  label: Korbit Withdrawal (Crypto) API
  slug: korbit-withdrawal-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korbit/openapi/korbit-withdrawal-crypto-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: korbit.co.kr
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - openai
hosts:
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: www.korbit.co.kr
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
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: docs.korbit.co.kr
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
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: ws-api.korbit.co.kr
  hsts: null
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
name: Korbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Korbit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Korbit
provider_slug: korbit
slug: korbit-domain-security
source_filename: korbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.korbit.co.kr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: false\n- host: docs.korbit.co.kr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: false\n- host: ws-api.korbit.co.kr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: korbit.co.kr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - openai\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/korbit/security/korbit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Cryptocurrency Exchange
- Digital Assets
- Trading
- Market Data
- Financial Services
- WebSocket
- South Korea
- Blockchain
- Real-Time
---

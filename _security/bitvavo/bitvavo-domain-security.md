---
api_specs:
- filename: bitvavo-exchange-websocket-asyncapi.yml
  format: yaml
  label: Bitvavo WebSocket API
  slug: websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/bitvavo/asyncapi/bitvavo-exchange-websocket-asyncapi.yml
- filename: bitvavo-market-data-pro-asyncapi.yml
  format: yaml
  label: Bitvavo Market Data Pro WebSocket API
  slug: market-data-pro-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/bitvavo/asyncapi/bitvavo-market-data-pro-asyncapi.yml
- filename: bitvavo-account-api-openapi.yml
  format: yaml
  label: Bitvavo Account API
  slug: bitvavo-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitvavo/openapi/bitvavo-account-api-openapi.yml
- filename: bitvavo-account-management-api-openapi.yml
  format: yaml
  label: Bitvavo Account Management API
  slug: bitvavo-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitvavo/openapi/bitvavo-account-management-api-openapi.yml
- filename: bitvavo-market-data-api-openapi.yml
  format: yaml
  label: Bitvavo Market data API
  slug: bitvavo-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitvavo/openapi/bitvavo-market-data-api-openapi.yml
- filename: bitvavo-subaccounts-api-openapi.yml
  format: yaml
  label: Bitvavo Subaccounts API
  slug: bitvavo-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitvavo/openapi/bitvavo-subaccounts-api-openapi.yml
- filename: bitvavo-synchronization-api-openapi.yml
  format: yaml
  label: Bitvavo Synchronization API
  slug: bitvavo-synchronization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitvavo/openapi/bitvavo-synchronization-api-openapi.yml
- filename: bitvavo-trading-api-openapi.yml
  format: yaml
  label: Bitvavo Trading API
  slug: bitvavo-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitvavo/openapi/bitvavo-trading-api-openapi.yml
- filename: bitvavo-transfer-api-openapi.yml
  format: yaml
  label: Bitvavo Transfer API
  slug: bitvavo-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitvavo/openapi/bitvavo-transfer-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bitvavo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb  7 05:11:25 2027 GMT
  host: bitvavo.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 14:42:38 2027 GMT
  host: account.bitvavo.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 08:32:16 2027 GMT
  host: docs.bitvavo.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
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
name: Bitvavo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bitvavo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bitvavo
provider_slug: bitvavo
slug: bitvavo-domain-security
source_filename: bitvavo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitvavo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:11:25 2027 GMT\n  hsts: null\n- host: account.bitvavo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 14:42:38 2027 GMT\n  hsts: null\n- host: docs.bitvavo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:32:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: bitvavo.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitvavo/security/bitvavo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Market Data
- Netherlands
---

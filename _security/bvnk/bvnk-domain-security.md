---
api_specs:
- filename: bvnk-address-api-openapi.yml
  format: yaml
  label: BVNK Address API
  slug: bvnk-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-address-api-openapi.yml
- filename: bvnk-asset-pool-api-openapi.yml
  format: yaml
  label: BVNK Asset Pool API
  slug: bvnk-asset-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-asset-pool-api-openapi.yml
- filename: bvnk-channels-api-openapi.yml
  format: yaml
  label: BVNK Channels API
  slug: bvnk-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-channels-api-openapi.yml
- filename: bvnk-currencies-api-openapi.yml
  format: yaml
  label: BVNK Currencies API
  slug: bvnk-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-currencies-api-openapi.yml
- filename: bvnk-export-api-openapi.yml
  format: yaml
  label: BVNK Export API
  slug: bvnk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-export-api-openapi.yml
- filename: bvnk-fee-api-openapi.yml
  format: yaml
  label: BVNK Fee API
  slug: bvnk-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-fee-api-openapi.yml
- filename: bvnk-key-pair-api-openapi.yml
  format: yaml
  label: BVNK Key Pair API
  slug: bvnk-key-pair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-key-pair-api-openapi.yml
- filename: bvnk-merchant-ids-api-openapi.yml
  format: yaml
  label: BVNK Merchant IDs API
  slug: bvnk-merchant-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-merchant-ids-api-openapi.yml
- filename: bvnk-network-api-openapi.yml
  format: yaml
  label: BVNK Network API
  slug: bvnk-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-network-api-openapi.yml
- filename: bvnk-payments-api-openapi.yml
  format: yaml
  label: BVNK Payments API
  slug: bvnk-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-payments-api-openapi.yml
- filename: bvnk-return-api-openapi.yml
  format: yaml
  label: BVNK Return API
  slug: bvnk-return-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-return-api-openapi.yml
- filename: bvnk-screening-api-openapi.yml
  format: yaml
  label: BVNK Screening API
  slug: bvnk-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-screening-api-openapi.yml
- filename: bvnk-trading-and-conversions-api-openapi.yml
  format: yaml
  label: BVNK Trading and Conversions API
  slug: bvnk-trading-and-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-trading-and-conversions-api-openapi.yml
- filename: bvnk-transaction-api-openapi.yml
  format: yaml
  label: BVNK Transaction API
  slug: bvnk-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-transaction-api-openapi.yml
- filename: bvnk-transaction-request-api-openapi.yml
  format: yaml
  label: BVNK Transaction Request API
  slug: bvnk-transaction-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-transaction-request-api-openapi.yml
- filename: bvnk-wallets-api-openapi.yml
  format: yaml
  label: BVNK Wallets API
  slug: bvnk-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bvnk/openapi/bvnk-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bvnk.com
  mta_sts: false
  mx: 2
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
hosts:
- cert_expires: Feb  8 09:21:09 2027 GMT
  host: www.bvnk.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: docs.bvnk.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 06:12:54 2027 GMT
  host: api.bvnk.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BVNK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BVNK, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BVNK
provider_slug: bvnk
slug: bvnk-domain-security
source_filename: bvnk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bvnk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 09:21:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bvnk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bvnk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 06:12:54 2027 GMT\n  hsts: null\ndomains:\n- domain: bvnk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n\
  \  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bvnk/security/bvnk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- Wallets
- Virtual Accounts
- Cross-Border Payments
- Financial Services
- Cards
- Digital Assets
- Banking
- Compliance
---

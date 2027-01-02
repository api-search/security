---
api_specs:
- filename: imbawallet-com-auth-api-openapi.yml
  format: yaml
  label: imbawallet-com Auth API
  slug: imbawallet-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imbawallet-com/openapi/imbawallet-com-auth-api-openapi.yml
- filename: imbawallet-com-balance-api-openapi.yml
  format: yaml
  label: imbawallet-com Balance API
  slug: imbawallet-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imbawallet-com/openapi/imbawallet-com-balance-api-openapi.yml
- filename: imbawallet-com-cards-api-openapi.yml
  format: yaml
  label: imbawallet-com Cards API
  slug: imbawallet-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imbawallet-com/openapi/imbawallet-com-cards-api-openapi.yml
- filename: imbawallet-com-catalog-api-openapi.yml
  format: yaml
  label: imbawallet-com Catalog API
  slug: imbawallet-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imbawallet-com/openapi/imbawallet-com-catalog-api-openapi.yml
- filename: imbawallet-com-deposit-api-openapi.yml
  format: yaml
  label: imbawallet-com Deposit API
  slug: imbawallet-com-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imbawallet-com/openapi/imbawallet-com-deposit-api-openapi.yml
- filename: imbawallet-com-withdrawals-api-openapi.yml
  format: yaml
  label: imbawallet-com Withdrawals API
  slug: imbawallet-com-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imbawallet-com/openapi/imbawallet-com-withdrawals-api-openapi.yml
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
  domain: imbawallet.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 02:33:26 2027 GMT
  host: imbawallet.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 04:06:20 2027 GMT
  host: api-docs.imbawallet.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: imbawallet-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for imbawallet-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: imbawallet-com
provider_slug: imbawallet-com
slug: imbawallet-com-domain-security
source_filename: imbawallet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imbawallet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:33:26 2027 GMT\n  hsts: false\n- host: api-docs.imbawallet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:06:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: imbawallet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imbawallet-com/security/imbawallet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Payments
- Cryptocurrency
- Virtual Cards
- Wallets
---

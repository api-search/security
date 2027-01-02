---
api_specs:
- filename: u-cash-account-api-openapi.yml
  format: yaml
  label: U.CASH Account API
  slug: u-cash-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-account-api-openapi.yml
- filename: u-cash-buy-api-openapi.yml
  format: yaml
  label: U.CASH Buy API
  slug: u-cash-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-buy-api-openapi.yml
- filename: u-cash-catalog-api-openapi.yml
  format: yaml
  label: U.CASH Catalog API
  slug: u-cash-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-catalog-api-openapi.yml
- filename: u-cash-prime-api-openapi.yml
  format: yaml
  label: U.CASH Prime API
  slug: u-cash-prime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-prime-api-openapi.yml
- filename: u-cash-sell-402-api-openapi.yml
  format: yaml
  label: U.CASH Sell (402) API
  slug: u-cash-sell-402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-sell-402-api-openapi.yml
- filename: u-cash-storefront-api-openapi.yml
  format: yaml
  label: U.CASH Storefront API
  slug: u-cash-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-storefront-api-openapi.yml
- filename: u-cash-subagents-api-openapi.yml
  format: yaml
  label: U.CASH Subagents API
  slug: u-cash-subagents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-subagents-api-openapi.yml
- filename: u-cash-ucp-api-openapi.yml
  format: yaml
  label: U.CASH UCP API
  slug: u-cash-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-ucp-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: u.cash
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 07:26:02 2027 GMT
  host: u.cash
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  3 07:26:02 2027 GMT
  host: agents.u.cash
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: U.CASH Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for U.CASH, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: U.CASH
provider_slug: u-cash
slug: u-cash-domain-security
source_filename: u-cash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: u.cash\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:26:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agents.u.cash\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:26:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: u.cash\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/u-cash/security/u-cash-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- Cryptocurrency
- DeFi
- Tokenization
---

---
api_specs:
- filename: tristero-assets-api-openapi.yml
  format: yaml
  label: Tristero Assets API
  slug: tristero-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tristero/openapi/tristero-assets-api-openapi.yml
- filename: tristero-orders-api-openapi.yml
  format: yaml
  label: Tristero Orders API
  slug: tristero-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tristero/openapi/tristero-orders-api-openapi.yml
- filename: tristero-pricing-api-openapi.yml
  format: yaml
  label: Tristero Pricing API
  slug: tristero-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tristero/openapi/tristero-pricing-api-openapi.yml
- filename: tristero-quotes-api-openapi.yml
  format: yaml
  label: Tristero Quotes API
  slug: tristero-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tristero/openapi/tristero-quotes-api-openapi.yml
- filename: tristero-trading-api-openapi.yml
  format: yaml
  label: Tristero Trading API
  slug: tristero-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tristero/openapi/tristero-trading-api-openapi.yml
- filename: tristero-wallets-api-openapi.yml
  format: yaml
  label: Tristero Wallets API
  slug: tristero-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tristero/openapi/tristero-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tristero.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 04:24:13 2027 GMT
  host: tristero.com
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
- cert_expires: Feb 13 05:24:41 2027 GMT
  host: docs.tristero.com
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
- cert_expires: Feb 20 16:07:45 2027 GMT
  host: feather-prod.tristero.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tristero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tristero, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tristero
provider_slug: tristero
slug: tristero-domain-security
source_filename: tristero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tristero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:24:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tristero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:24:41 2027 GMT\n  hsts: false\n- host: feather-prod.tristero.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:07:45 2027 GMT\n  hsts: false\ndomains:\n- domain: tristero.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tristero/security/tristero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Trading
- DeFi
- Cross-Chain
- Web3
- Margin Trading
- Dark Pools
---

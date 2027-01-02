---
api_specs:
- filename: shieldz-cash-invoices-api-openapi.yml
  format: yaml
  label: Shieldz Invoices API
  slug: shieldz-cash-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-invoices-api-openapi.yml
- filename: shieldz-cash-payment-links-api-openapi.yml
  format: yaml
  label: Shieldz Payment links API
  slug: shieldz-cash-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-payment-links-api-openapi.yml
- filename: shieldz-cash-prices-api-openapi.yml
  format: yaml
  label: Shieldz Prices API
  slug: shieldz-cash-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-prices-api-openapi.yml
- filename: shieldz-cash-products-api-openapi.yml
  format: yaml
  label: Shieldz Products API
  slug: shieldz-cash-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: shieldz.cash
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 02:29:51 2027 GMT
  host: shieldz.cash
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shieldz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shieldz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Shieldz
provider_slug: shieldz-cash
slug: shieldz-cash-domain-security
source_filename: shieldz-cash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shieldz.cash\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:29:51 2027 GMT\n  hsts: null\ndomains:\n- domain: shieldz.cash\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shieldz-cash/security/shieldz-cash-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Crypto Payments
- Non-custodial
- Payment Gateway
- Checkout
- Stablecoin Settlement
---

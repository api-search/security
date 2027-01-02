---
api_specs:
- filename: payzum-com-buyer-api-openapi.yml
  format: yaml
  label: Payzum Buyer API
  slug: payzum-com-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-buyer-api-openapi.yml
- filename: payzum-com-export-api-openapi.yml
  format: yaml
  label: Payzum Export API
  slug: payzum-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-export-api-openapi.yml
- filename: payzum-com-mass-payout-evm-api-openapi.yml
  format: yaml
  label: Payzum Mass Payout Evm API
  slug: payzum-com-mass-payout-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-mass-payout-evm-api-openapi.yml
- filename: payzum-com-mass-payout-utxo-api-openapi.yml
  format: yaml
  label: Payzum Mass Payout Utxo API
  slug: payzum-com-mass-payout-utxo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-mass-payout-utxo-api-openapi.yml
- filename: payzum-com-nc-payout-api-openapi.yml
  format: yaml
  label: Payzum Nc Payout API
  slug: payzum-com-nc-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-nc-payout-api-openapi.yml
- filename: payzum-com-operator-api-openapi.yml
  format: yaml
  label: Payzum Operator API
  slug: payzum-com-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-operator-api-openapi.yml
- filename: payzum-com-payments-api-openapi.yml
  format: yaml
  label: Payzum Payments API
  slug: payzum-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-payments-api-openapi.yml
- filename: payzum-com-public-api-openapi.yml
  format: yaml
  label: Payzum Public API
  slug: payzum-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-public-api-openapi.yml
- filename: payzum-com-x402-api-openapi.yml
  format: yaml
  label: Payzum X402 API
  slug: payzum-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: payzum.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 23:04:55 2027 GMT
  host: payzum.com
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
name: Payzum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payzum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Payzum
provider_slug: payzum-com
slug: payzum-com-domain-security
source_filename: payzum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payzum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:04:55 2027 GMT\n  hsts: null\ndomains:\n- domain: payzum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payzum-com/security/payzum-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Cryptocurrency
- Payment Gateway
- Stablecoins
- Checkout
- Webhook
- Payouts
- x402
---

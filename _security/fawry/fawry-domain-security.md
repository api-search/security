---
api_specs:
- filename: fawry-installments-api-openapi.yml
  format: yaml
  label: Fawry Installments API
  slug: fawry-installments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fawry/openapi/fawry-installments-api-openapi.yml
- filename: fawry-orders-api-openapi.yml
  format: yaml
  label: Fawry Orders API
  slug: fawry-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fawry/openapi/fawry-orders-api-openapi.yml
- filename: fawry-payments-api-openapi.yml
  format: yaml
  label: Fawry Payments API
  slug: fawry-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fawry/openapi/fawry-payments-api-openapi.yml
- filename: fawry-refunds-api-openapi.yml
  format: yaml
  label: Fawry Refunds API
  slug: fawry-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fawry/openapi/fawry-refunds-api-openapi.yml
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
  domain: fawry.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fawrystaging.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 17:39:55 2027 GMT
  host: fawry.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.fawrystaging.com
  https: false
  https_record:
    present: false
- host: atfawry.fawrystaging.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fawry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fawry, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fawry
provider_slug: fawry
slug: fawry-domain-security
source_filename: fawry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fawry.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:39:55 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: developer.fawrystaging.com\n  https_record:\n    present: false\n  https: false\n- host: atfawry.fawrystaging.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fawry.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fawrystaging.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fawry/security/fawry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- E-Payments
- Digital Finance
- Fintech
- Egypt
- Cards
- Wallets
- Bill Payments
- Point-of-Sale
- Microfinance
- Installments
- 3D Secure
- Refunds
- Webhook
- Mobile SDK
- E-Commerce Plugins
- Magento
- Shopify
- WooCommerce
- MENA
---

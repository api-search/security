---
api_specs:
- filename: seel-bill-api-openapi.yml
  format: yaml
  label: Seel Bill API
  slug: seel-bill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-bill-api-openapi.yml
- filename: seel-claim-api-openapi.yml
  format: yaml
  label: Seel Claim API
  slug: seel-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-claim-api-openapi.yml
- filename: seel-contract-api-openapi.yml
  format: yaml
  label: Seel Contract API
  slug: seel-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-contract-api-openapi.yml
- filename: seel-event-api-openapi.yml
  format: yaml
  label: Seel Event API
  slug: seel-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-event-api-openapi.yml
- filename: seel-fulfillment-api-openapi.yml
  format: yaml
  label: Seel Fulfillment API
  slug: seel-fulfillment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-fulfillment-api-openapi.yml
- filename: seel-merchant-api-openapi.yml
  format: yaml
  label: Seel Merchant API
  slug: seel-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-merchant-api-openapi.yml
- filename: seel-order-api-openapi.yml
  format: yaml
  label: Seel Order API
  slug: seel-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-order-api-openapi.yml
- filename: seel-product-api-openapi.yml
  format: yaml
  label: Seel Product API
  slug: seel-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-product-api-openapi.yml
- filename: seel-quote-api-openapi.yml
  format: yaml
  label: Seel Quote API
  slug: seel-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-quote-api-openapi.yml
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
  domain: seel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Mar  5 13:02:47 2027 GMT
  host: seel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 10:14:31 2027 GMT
  host: developer.seel.com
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
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: api-test.seel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Seel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Seel
provider_slug: seel
slug: seel-domain-security
source_filename: seel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:02:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.seel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:14:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-test.seel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: seel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seel/security/seel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Insurance
- Post-Purchase
- Returns
- Extended Warranty
- Fraud Prevention
- Payments
---

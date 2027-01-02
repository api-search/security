---
api_specs:
- filename: loop-returns-cart-api-openapi.yml
  format: yaml
  label: Loop Returns Cart API
  slug: loop-returns-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop-returns/openapi/loop-returns-cart-api-openapi.yml
- filename: loop-returns-destinations-api-openapi.yml
  format: yaml
  label: Loop Returns Destinations API
  slug: loop-returns-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop-returns/openapi/loop-returns-destinations-api-openapi.yml
- filename: loop-returns-fraud-reports-api-openapi.yml
  format: yaml
  label: Loop Returns Fraud Reports API
  slug: loop-returns-fraud-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop-returns/openapi/loop-returns-fraud-reports-api-openapi.yml
- filename: loop-returns-label-requests-api-openapi.yml
  format: yaml
  label: Loop Returns Label Requests API
  slug: loop-returns-label-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop-returns/openapi/loop-returns-label-requests-api-openapi.yml
- filename: loop-returns-programmatic-webhooks-api-openapi.yml
  format: yaml
  label: Loop Returns Programmatic Webhooks API
  slug: loop-returns-programmatic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop-returns/openapi/loop-returns-programmatic-webhooks-api-openapi.yml
- filename: loop-returns-return-actions-api-openapi.yml
  format: yaml
  label: Loop Returns Return Actions API
  slug: loop-returns-return-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop-returns/openapi/loop-returns-return-actions-api-openapi.yml
- filename: loop-returns-return-data-api-openapi.yml
  format: yaml
  label: Loop Returns Return Data API
  slug: loop-returns-return-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop-returns/openapi/loop-returns-return-data-api-openapi.yml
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
  domain: loopreturns.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 27 08:23:04 2027 GMT
  host: www.loopreturns.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 06:18:41 2027 GMT
  host: docs.loopreturns.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  1 21:39:17 2027 GMT
  host: api.loopreturns.com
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
name: Loop Returns Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loop Returns, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Loop Returns
provider_slug: loop-returns
slug: loop-returns-domain-security
source_filename: loop-returns-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.loopreturns.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:23:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.loopreturns.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:18:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.loopreturns.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 21:39:17 2027 GMT\n  hsts: null\ndomains:\n- domain: loopreturns.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loop-returns/security/loop-returns-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Returns
- E-Commerce
- Refunds
- Shipping
- Post-Purchase
- Shopify
- Fraud Prevention
- Retail
---

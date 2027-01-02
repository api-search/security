---
api_specs:
- filename: tradify-customers-api-openapi.yml
  format: yaml
  label: Tradify Customers API
  slug: tradify-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradify/openapi/tradify-customers-api-openapi.yml
- filename: tradify-invoices-api-openapi.yml
  format: yaml
  label: Tradify Invoices API
  slug: tradify-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradify/openapi/tradify-invoices-api-openapi.yml
- filename: tradify-jobs-api-openapi.yml
  format: yaml
  label: Tradify Jobs API
  slug: tradify-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradify/openapi/tradify-jobs-api-openapi.yml
- filename: tradify-quotes-api-openapi.yml
  format: yaml
  label: Tradify Quotes API
  slug: tradify-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradify/openapi/tradify-quotes-api-openapi.yml
- filename: tradify-timesheets-api-openapi.yml
  format: yaml
  label: Tradify Timesheets API
  slug: tradify-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradify/openapi/tradify-timesheets-api-openapi.yml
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
  domain: tradifyhq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  8 04:07:06 2027 GMT
  host: www.tradifyhq.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tradify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tradify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tradify
provider_slug: tradify
slug: tradify-domain-security
source_filename: tradify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tradifyhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:07:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradifyhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradify/security/tradify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Management
- Trade
- Field Service Management
- Scheduling
- Quoting
- Invoicing
- Timesheets
- Contractors
- Software-as-a-Service
---

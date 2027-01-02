---
api_specs:
- filename: payerset-billing-codes-api-openapi.yml
  format: yaml
  label: Payerset Billing Codes API
  slug: payerset-billing-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payerset/openapi/payerset-billing-codes-api-openapi.yml
- filename: payerset-hospital-mrf-api-openapi.yml
  format: yaml
  label: Payerset Hospital MRF API
  slug: payerset-hospital-mrf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payerset/openapi/payerset-hospital-mrf-api-openapi.yml
- filename: payerset-payers-api-openapi.yml
  format: yaml
  label: Payerset Payers API
  slug: payerset-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payerset/openapi/payerset-payers-api-openapi.yml
- filename: payerset-providers-api-openapi.yml
  format: yaml
  label: Payerset Providers API
  slug: payerset-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payerset/openapi/payerset-providers-api-openapi.yml
- filename: payerset-rates-api-openapi.yml
  format: yaml
  label: Payerset Rates API
  slug: payerset-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payerset/openapi/payerset-rates-api-openapi.yml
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
  domain: payerset.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Feb 23 15:45:21 2027 GMT
  host: www.payerset.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 21:46:20 2027 GMT
  host: docs.payerset.com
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
- host: api.payerset.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Payerset Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payerset, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Payerset
provider_slug: payerset
slug: payerset-domain-security
source_filename: payerset-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.payerset.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:45:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.payerset.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 21:46:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.payerset.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: payerset.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  - notion\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n \
  \   published: false\n"
source_yaml_url: https://artifacts.apis.io/payerset/security/payerset-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Price Transparency
- Negotiated Rates
- Machine-Readable Files
- Payer Data
---

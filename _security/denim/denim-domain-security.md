---
api_specs:
- filename: denim-companies-api-openapi.yml
  format: yaml
  label: Denim Companies API
  slug: denim-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/denim/openapi/denim-companies-api-openapi.yml
- filename: denim-debtors-api-openapi.yml
  format: yaml
  label: Denim Debtors API
  slug: denim-debtors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/denim/openapi/denim-debtors-api-openapi.yml
- filename: denim-jobs-api-openapi.yml
  format: yaml
  label: Denim Jobs API
  slug: denim-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/denim/openapi/denim-jobs-api-openapi.yml
- filename: denim-jobs-v2-api-openapi.yml
  format: yaml
  label: Denim Jobs V2 API
  slug: denim-jobs-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/denim/openapi/denim-jobs-v2-api-openapi.yml
- filename: denim-payees-api-openapi.yml
  format: yaml
  label: Denim Payees API
  slug: denim-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/denim/openapi/denim-payees-api-openapi.yml
- filename: denim-transactions-api-openapi.yml
  format: yaml
  label: Denim Transactions API
  slug: denim-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/denim/openapi/denim-transactions-api-openapi.yml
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
  domain: denim.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - slack
  - twilio
hosts:
- cert_expires: Jan 28 18:58:59 2027 GMT
  host: denim.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 02:30:17 2027 GMT
  host: app.denim.com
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
- cert_expires: Feb 11 02:30:17 2027 GMT
  host: staging.denim.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Denim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Denim, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Denim
provider_slug: denim
slug: denim-domain-security
source_filename: denim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: denim.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:58:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.denim.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:30:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: staging.denim.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:30:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: denim.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - slack\n  - twilio\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/denim/security/denim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Freight
- Factoring
- Payments
- Logistics
- Trucking
- Fintech
- Back Office
---

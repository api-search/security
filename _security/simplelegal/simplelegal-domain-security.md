---
api_specs:
- filename: simplelegal-cost-codes-api-openapi.yml
  format: yaml
  label: SimpleLegal Cost Codes API
  slug: simplelegal-cost-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelegal/openapi/simplelegal-cost-codes-api-openapi.yml
- filename: simplelegal-invoices-api-openapi.yml
  format: yaml
  label: SimpleLegal Invoices API
  slug: simplelegal-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelegal/openapi/simplelegal-invoices-api-openapi.yml
- filename: simplelegal-matters-api-openapi.yml
  format: yaml
  label: SimpleLegal Matters API
  slug: simplelegal-matters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelegal/openapi/simplelegal-matters-api-openapi.yml
- filename: simplelegal-payments-api-openapi.yml
  format: yaml
  label: SimpleLegal Payments API
  slug: simplelegal-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelegal/openapi/simplelegal-payments-api-openapi.yml
- filename: simplelegal-users-api-openapi.yml
  format: yaml
  label: SimpleLegal Users API
  slug: simplelegal-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelegal/openapi/simplelegal-users-api-openapi.yml
- filename: simplelegal-vendors-api-openapi.yml
  format: yaml
  label: SimpleLegal Vendors API
  slug: simplelegal-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelegal/openapi/simplelegal-vendors-api-openapi.yml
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
  domain: simplelegal.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 14 08:01:21 2027 GMT
  host: www.simplelegal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 08:01:21 2027 GMT
  host: developer.simplelegal.com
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
- cert_expires: Feb 14 08:01:21 2027 GMT
  host: app.simplelegal.com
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
name: SimpleLegal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimpleLegal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SimpleLegal
provider_slug: simplelegal
slug: simplelegal-domain-security
source_filename: simplelegal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.simplelegal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:01:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.simplelegal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:01:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.simplelegal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:01:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: simplelegal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplelegal/security/simplelegal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Billing
- Enterprise Legal Management
- Legal Operations
- Matter Management
- Vendor Management
---

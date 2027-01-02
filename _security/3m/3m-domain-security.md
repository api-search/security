---
api_specs:
- filename: 3m-deliveries-api-openapi.yml
  format: yaml
  label: 3M Deliveries API
  slug: 3m-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3m/openapi/3m-deliveries-api-openapi.yml
- filename: 3m-invoices-api-openapi.yml
  format: yaml
  label: 3M Invoices API
  slug: 3m-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3m/openapi/3m-invoices-api-openapi.yml
- filename: 3m-orders-api-openapi.yml
  format: yaml
  label: 3M Orders API
  slug: 3m-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3m/openapi/3m-orders-api-openapi.yml
- filename: 3m-products-api-openapi.yml
  format: yaml
  label: 3M Products API
  slug: 3m-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3m/openapi/3m-products-api-openapi.yml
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
  domain: 3m.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 18 02:41:13 2027 GMT
  host: www.3m.com
  hsts: null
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
- cert_expires: Feb  2 23:43:43 2027 GMT
  host: developer.3m.com
  hsts: true
  hsts_max_age: 63072000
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
- host: api.3m.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 3M Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3M, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 3M
provider_slug: 3m
slug: 3m-domain-security
source_filename: 3m-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.3m.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:41:13 2027 GMT\n  hsts: null\n- host: developer.3m.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:43:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.3m.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: 3m.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/3m/security/3m-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Industrial
- Manufacturing
- Supply Chain
- Fortune 100
- Automotive
- Consumer
- Electronics
- Safety
- Transportation
- Industrial Adhesives
- Healthcare - Industrial - Manufacturing - Supply Chain - Fortune 100
---

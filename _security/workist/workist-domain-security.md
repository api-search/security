---
api_specs:
- filename: workist-delivery-notes-api-openapi.yml
  format: yaml
  label: Workist Delivery Notes API
  slug: workist-delivery-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-delivery-notes-api-openapi.yml
- filename: workist-invoices-api-openapi.yml
  format: yaml
  label: Workist Invoices API
  slug: workist-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-invoices-api-openapi.yml
- filename: workist-list-of-services-api-openapi.yml
  format: yaml
  label: Workist List Of Services API
  slug: workist-list-of-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-list-of-services-api-openapi.yml
- filename: workist-master-data-api-openapi.yml
  format: yaml
  label: Workist Master Data API
  slug: workist-master-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-master-data-api-openapi.yml
- filename: workist-order-confirmations-api-openapi.yml
  format: yaml
  label: Workist Order Confirmations API
  slug: workist-order-confirmations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-order-confirmations-api-openapi.yml
- filename: workist-orders-api-openapi.yml
  format: yaml
  label: Workist Orders API
  slug: workist-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-orders-api-openapi.yml
- filename: workist-property-bills-api-openapi.yml
  format: yaml
  label: Workist Property Bills API
  slug: workist-property-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-property-bills-api-openapi.yml
- filename: workist-rfq-api-openapi.yml
  format: yaml
  label: Workist Rfq API
  slug: workist-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-rfq-api-openapi.yml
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
  domain: workist.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 03:45:45 2027 GMT
  host: www.workist.com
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
- cert_expires: Feb 23 08:22:38 2027 GMT
  host: docs.workist.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 28 11:55:01 2027 GMT
  host: api.workist.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workist, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workist
provider_slug: workist
slug: workist-domain-security
source_filename: workist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.workist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:45:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.workist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:22:38 2027 GMT\n  hsts: false\n- host: api.workist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 11:55:01 2027 GMT\n  hsts: false\ndomains:\n- domain: workist.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/workist/security/workist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Documents
- Document Processing
- Artificial Intelligence
- Automation
- Order
- Invoices
- ERP
- B2B
- Master Data
---

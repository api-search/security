---
api_specs:
- filename: procuros-all-transactions-api-openapi.yml
  format: yaml
  label: Procuros All Transactions API
  slug: procuros-all-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procuros/openapi/procuros-all-transactions-api-openapi.yml
- filename: procuros-incoming-transactions-api-openapi.yml
  format: yaml
  label: Procuros Incoming Transactions API
  slug: procuros-incoming-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procuros/openapi/procuros-incoming-transactions-api-openapi.yml
- filename: procuros-misc-api-openapi.yml
  format: yaml
  label: Procuros Misc API
  slug: procuros-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procuros/openapi/procuros-misc-api-openapi.yml
- filename: procuros-outgoing-transactions-api-openapi.yml
  format: yaml
  label: Procuros Outgoing Transactions API
  slug: procuros-outgoing-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procuros/openapi/procuros-outgoing-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: procuros.io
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
- cert_expires: Jan 24 18:39:30 2027 GMT
  host: procuros.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 23:28:47 2027 GMT
  host: docs.procuros.io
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
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.procuros.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Procuros Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Procuros, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Procuros
provider_slug: procuros
slug: procuros-domain-security
source_filename: procuros-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: procuros.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:39:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.procuros.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:28:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.procuros.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: procuros.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/procuros/security/procuros-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- EDI
- E-Invoicing
- Supply Chain
- Procurement
- B2B Integration
- Logistics
- ERP Integration
---

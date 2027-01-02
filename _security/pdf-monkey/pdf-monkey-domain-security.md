---
api_specs:
- filename: pdf-monkey-authentication-api-openapi.yml
  format: yaml
  label: PDF Monkey Authentication API
  slug: pdf-monkey-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-monkey/openapi/pdf-monkey-authentication-api-openapi.yml
- filename: pdf-monkey-documents-api-openapi.yml
  format: yaml
  label: PDF Monkey Documents API
  slug: pdf-monkey-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-monkey/openapi/pdf-monkey-documents-api-openapi.yml
- filename: pdf-monkey-templates-api-openapi.yml
  format: yaml
  label: PDF Monkey Templates API
  slug: pdf-monkey-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-monkey/openapi/pdf-monkey-templates-api-openapi.yml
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
  domain: pdfmonkey.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 00:19:24 2027 GMT
  host: www.pdfmonkey.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 03:12:37 2027 GMT
  host: pdfmonkey.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 18 01:08:18 2027 GMT
  host: api.pdfmonkey.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PDF Monkey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF Monkey, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PDF Monkey
provider_slug: pdf-monkey
slug: pdf-monkey-domain-security
source_filename: pdf-monkey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pdfmonkey.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:19:24 2027 GMT\n  hsts: false\n- host: pdfmonkey.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:12:37 2027 GMT\n  hsts: false\n- host: api.pdfmonkey.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:08:18 2027 GMT\n  hsts: null\ndomains:\n- domain: pdfmonkey.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdf-monkey/security/pdf-monkey-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- PDF
- Document Generation
- Templates
- Handlebars
- REST API
- Webhook
---

---
api_specs:
- filename: anvil-fill-api-openapi.yml
  format: yaml
  label: Anvil Fill API
  slug: anvil-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anvil/openapi/anvil-fill-api-openapi.yml
- filename: anvil-generate-pdf-api-openapi.yml
  format: yaml
  label: Anvil Generate Pdf API
  slug: anvil-generate-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anvil/openapi/anvil-generate-pdf-api-openapi.yml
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
  domain: useanvil.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
  - twilio
hosts:
- cert_expires: Feb  3 17:40:50 2027 GMT
  host: www.useanvil.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:41:00 2027 GMT
  host: app.useanvil.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Anvil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anvil, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Anvil
provider_slug: anvil
slug: anvil-domain-security
source_filename: anvil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.useanvil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:40:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.useanvil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: useanvil.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anvil/security/anvil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- PDF Filling
- PDF Generation
- E-Signature
- Document Automation
- OCR
- Document AI
- GraphQL
- REST
- Workflows
- Web Forms
- Paperwork Automation
---

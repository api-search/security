---
api_specs:
- filename: triplebooks-com-openapi-generated.yml
  format: yaml
  label: TripleBooks API
  slug: triplebooks-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplebooks-com/openapi/_ae-authored/triplebooks-com-openapi-generated.yml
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
  domain: triplebooks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 19:58:48 2027 GMT
  host: triplebooks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 19:03:48 2027 GMT
  host: docs.triplebooks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 18:35:16 2027 GMT
  host: app.triplebooks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TripleBooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TripleBooks, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: TripleBooks
provider_slug: triplebooks-com
slug: triplebooks-com-domain-security
source_filename: triplebooks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: triplebooks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:58:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.triplebooks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:03:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.triplebooks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:35:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: triplebooks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/triplebooks-com/security/triplebooks-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Payroll
- Invoicing
- Cap Table
- Multi-Entity
- Finance Automation
---

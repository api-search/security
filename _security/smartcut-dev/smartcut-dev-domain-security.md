---
api_specs:
- filename: smartcut-dev-openapi-openapi.json
  format: json
  label: SmartCut API V3 Openapi API
  slug: smartcut-api-v3-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartcut-dev/openapi/_original/smartcut-dev-openapi-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartcut.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 22 10:08:41 2027 GMT
  host: smartcut.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 19:17:56 2027 GMT
  host: api.smartcut.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: smartcut-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for smartcut-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: smartcut-dev
provider_slug: smartcut-dev
slug: smartcut-dev-domain-security
source_filename: smartcut-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartcut.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 10:08:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smartcut.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:17:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: smartcut.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartcut-dev/security/smartcut-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Developer Tools
- Automation
- CI/CD
---

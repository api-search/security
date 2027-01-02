---
api_specs:
- filename: gamedesigner-guide-openapi-generated.yml
  format: yaml
  label: Game Designer API
  slug: gamedesigner-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamedesigner-guide/openapi/_ae-authored/gamedesigner-guide-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gamedesigner.guide
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 15:10:07 2027 GMT
  host: gamedesigner.guide
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Game Designer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Game Designer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Game Designer
provider_slug: gamedesigner-guide
slug: gamedesigner-guide-domain-security
source_filename: gamedesigner-guide-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gamedesigner.guide\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:10:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gamedesigner.guide\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gamedesigner-guide/security/gamedesigner-guide-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Game Design
- Education
- Guides
- Books
- Community
---

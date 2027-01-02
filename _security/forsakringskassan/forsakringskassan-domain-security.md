---
api_specs:
- filename: forsakringskassan-rtfkompletteringcontroller-api-openapi.yml
  format: yaml
  label: Försäkringskassan Rtf Komplettering Controller API
  slug: forsakringskassan-rtfkompletteringcontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forsakringskassan/openapi/forsakringskassan-rtfkompletteringcontroller-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: forsakringskassan.se
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 13:59:22 2027 GMT
  host: forsakringskassan.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Försäkringskassan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Försäkringskassan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Försäkringskassan
provider_slug: forsakringskassan
slug: forsakringskassan-domain-security
source_filename: forsakringskassan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forsakringskassan.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:59:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: forsakringskassan.se\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forsakringskassan/security/forsakringskassan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Social Security
- Sweden
- Public Sector
---

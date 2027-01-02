---
api_specs:
- filename: noogat-app-openapi-generated.yml
  format: yaml
  label: Noogat API
  slug: noogat-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noogat-app/openapi/_ae-authored/noogat-app-openapi-generated.yml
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
  domain: noogat.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 14:05:18 2027 GMT
  host: noogat.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 16:21:09 2027 GMT
  host: app.noogat.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Noogat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Noogat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Noogat
provider_slug: noogat-app
slug: noogat-app-domain-security
source_filename: noogat-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: noogat.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 14:05:18 2027 GMT\n  hsts: false\n- host: app.noogat.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 16:21:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: noogat.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/noogat-app/security/noogat-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Voice Notes
- Artificial Intelligence
- Productivity
- iOS
- Privacy
---

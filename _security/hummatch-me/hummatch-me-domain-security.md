---
api_specs:
- filename: hummatch-me-api-openapi.yml
  format: yaml
  label: HumMatch Partner API API
  slug: hummatch-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummatch-me/openapi/_original/hummatch-me-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hummatch.me
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 16:30:46 2027 GMT
  host: hummatch.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HumMatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HumMatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: HumMatch
provider_slug: hummatch-me
slug: hummatch-me-domain-security
source_filename: hummatch-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hummatch.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:30:46 2027 GMT\n  hsts: false\ndomains:\n- domain: hummatch.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hummatch-me/security/hummatch-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Vocal
- Music
- Karaoke
- Voice
---

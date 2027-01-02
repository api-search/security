---
api_specs:
- filename: nomos-pro-search-api-openapi.yml
  format: yaml
  label: Nomos Search API
  slug: nomos-pro-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos-pro/openapi/nomos-pro-search-api-openapi.yml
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
  domain: nomos.pro
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  8 19:19:54 2027 GMT
  host: nomos.pro
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  8 19:19:54 2027 GMT
  host: api.nomos.pro
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nomos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nomos, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Nomos
provider_slug: nomos-pro
slug: nomos-pro-domain-security
source_filename: nomos-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nomos.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:19:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nomos.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:19:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nomos.pro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nomos-pro/security/nomos-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Regulatory
- Compliance
- Monitoring
- Legislative
---

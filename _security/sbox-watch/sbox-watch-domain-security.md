---
api_specs:
- filename: sbox-watch-analytics-api-openapi.yml
  format: yaml
  label: s&box Watch Analytics API
  slug: sbox-watch-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sbox-watch/openapi/sbox-watch-analytics-api-openapi.yml
- filename: sbox-watch-public-data-api-openapi.yml
  format: yaml
  label: s&box Watch Public data API
  slug: sbox-watch-public-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sbox-watch/openapi/sbox-watch-public-data-api-openapi.yml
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
  domain: sbox.watch
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 22:32:56 2027 GMT
  host: sbox.watch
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: s&box Watch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for s&box Watch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: s&box Watch
provider_slug: sbox-watch
slug: sbox-watch-domain-security
source_filename: sbox-watch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sbox.watch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:32:56 2027 GMT\n  hsts: false\ndomains:\n- domain: sbox.watch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sbox-watch/security/sbox-watch-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Gaming
- Analytics
- Real-Time
- Community
- Sandbox
---

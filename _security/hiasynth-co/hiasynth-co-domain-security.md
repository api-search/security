---
api_specs:
- filename: hiasynth-co-openapi-generated.yml
  format: yaml
  label: Hiasynth AB API
  slug: hiasynth-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiasynth-co/openapi/_ae-authored/hiasynth-co-openapi-generated.yml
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
  domain: hiasynth.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 11:42:22 2027 GMT
  host: hiasynth.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 13:45:33 2027 GMT
  host: mcp.hiasynth.co
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Hiasynth AB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hiasynth AB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hiasynth AB
provider_slug: hiasynth-co
slug: hiasynth-co-domain-security
source_filename: hiasynth-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hiasynth.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:42:22 2027 GMT\n  hsts: false\n- host: mcp.hiasynth.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:45:33 2027 GMT\n  hsts: null\ndomains:\n- domain: hiasynth.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hiasynth-co/security/hiasynth-co-domain-security.yml
summary_line: TLSv1.3
tags:
- synthetic population
- Market Analysis
- Ai Data
- Europe
---

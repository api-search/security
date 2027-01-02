---
api_specs:
- filename: fanlinewire-com-openapi-generated.yml
  format: yaml
  label: fanlinewire-com API
  slug: fanlinewire-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanlinewire-com/openapi/_ae-authored/fanlinewire-com-openapi-generated.yml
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
  domain: fanlinewire.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 22:18:52 2027 GMT
  host: fanlinewire.com
  hsts: null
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
- cert_expires: Feb  5 19:00:24 2027 GMT
  host: api.fanlinewire.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: fanlinewire-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fanlinewire-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: fanlinewire-com
provider_slug: fanlinewire-com
slug: fanlinewire-com-domain-security
source_filename: fanlinewire-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fanlinewire.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:18:52 2027 GMT\n  hsts: null\n- host: api.fanlinewire.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:00:24 2027 GMT\n  hsts: false\ndomains:\n- domain: fanlinewire.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fanlinewire-com/security/fanlinewire-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports
- Betting
- Odds API
- Real-Time
- FanDuel
- Data
---

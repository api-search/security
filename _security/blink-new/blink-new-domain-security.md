---
api_specs:
- filename: blink-new-core-openapi-generated.yml
  format: yaml
  label: Blink core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink-new/openapi/_ae-authored/blink-new-core-openapi-generated.yml
- filename: blink-new-extend-openapi-generated.yml
  format: yaml
  label: Blink Extend API
  slug: extend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink-new/openapi/_ae-authored/blink-new-extend-openapi-generated.yml
- filename: blink-new-reference-openapi-generated.yml
  format: yaml
  label: Blink Reference API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink-new/openapi/_ae-authored/blink-new-reference-openapi-generated.yml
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
  domain: blink.new
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb  9 20:41:03 2027 GMT
  host: blink.new
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: core.blink.new
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blink, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blink
provider_slug: blink-new
slug: blink-new-domain-security
source_filename: blink-new-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blink.new\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:41:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: core.blink.new\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: blink.new\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blink-new/security/blink-new-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web App
- Mobile App
- AI Builder
- SaaS Platform
- Payments
- Database
- Templates
- Agents
---

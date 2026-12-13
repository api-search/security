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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: blink.new
  spf: true
hosts:
- cert_expires: Feb 27 23:17:46 2027 GMT
  host: blink.new
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blink
provider_slug: blink-new
slug: blink-new-domain-security
source_filename: blink-new-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blink.new\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:17:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blink.new\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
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

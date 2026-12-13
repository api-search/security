---
api_specs:
- filename: taufunctions-com-openapi-generated.yml
  format: yaml
  label: TauFunctions API
  slug: taufunctions-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taufunctions-com/openapi/_ae-authored/taufunctions-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: taufunctions.com
  spf: true
hosts:
- cert_expires: Jan  3 22:08:45 2027 GMT
  host: taufunctions.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TauFunctions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TauFunctions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TauFunctions
provider_slug: taufunctions-com
slug: taufunctions-com-domain-security
source_filename: taufunctions-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taufunctions.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 22:08:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: taufunctions.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taufunctions-com/security/taufunctions-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Serverless
- Functions
- Cloud
- Platform
---

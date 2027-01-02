---
api_specs:
- filename: conductor-build-openapi-generated.yml
  format: yaml
  label: Conductor API
  slug: conductor-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor-build/openapi/_ae-authored/conductor-build-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: conductor.build
  spf: true
hosts:
- cert_expires: Mar  9 00:29:00 2027 GMT
  host: conductor.build
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Conductor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conductor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Conductor
provider_slug: conductor-build
slug: conductor-build-domain-security
source_filename: conductor-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: conductor.build\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 00:29:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: conductor.build\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conductor-build/security/conductor-build-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Cloud
- Collaboration
- Development
- Automation
---

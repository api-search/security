---
api_specs:
- filename: autosana-openapi-generated.yml
  format: yaml
  label: Autosana API
  slug: autosana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autosana/openapi/_ae-authored/autosana-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: autosana.ai
  spf: true
hosts:
- cert_expires: Jan 16 01:54:38 2027 GMT
  host: autosana.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Autosana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autosana, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Autosana
provider_slug: autosana
slug: autosana-domain-security
source_filename: autosana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autosana.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 01:54:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: autosana.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autosana/security/autosana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Testing
- End-to-End Testing
- Mobile Testing
- Quality Assurance
- Artificial Intelligence
- MCP
- CI/CD
---

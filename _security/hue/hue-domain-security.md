---
api_specs:
- filename: hue-openapi-generated.yml
  format: yaml
  label: Hue API
  slug: hue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hue/openapi/_ae-authored/hue-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hue.run
  spf: true
hosts:
- cert_expires: Feb 19 01:55:52 2027 GMT
  host: hue.run
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hue, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hue
provider_slug: hue
slug: hue-domain-security
source_filename: hue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hue.run\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 01:55:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hue.run\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hue/security/hue-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Simulation
- Evaluations
- Testing
- Observability
- MCP
---

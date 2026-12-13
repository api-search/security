---
api_specs:
- filename: tillpad-dev-api-openapi.json
  format: json
  label: Tillpad Api API
  slug: tillpad-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tillpad-dev/openapi/_original/tillpad-dev-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tillpad.dev
  spf: true
hosts:
- cert_expires: Jan 11 16:48:49 2027 GMT
  host: tillpad.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tillpad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tillpad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tillpad
provider_slug: tillpad-dev
slug: tillpad-dev-domain-security
source_filename: tillpad-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tillpad.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 16:48:49 2027 GMT\n  hsts: false\ndomains:\n- domain: tillpad.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tillpad-dev/security/tillpad-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agents
- Tools
- Productivity
- Cost-Control
- Company
---

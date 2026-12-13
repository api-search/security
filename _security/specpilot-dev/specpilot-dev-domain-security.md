---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: specpilot.dev
  spf: true
hosts:
- cert_expires: Jan 20 14:31:00 2027 GMT
  host: specpilot.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SpecPilot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpecPilot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SpecPilot
provider_slug: specpilot-dev
slug: specpilot-dev-domain-security
source_filename: specpilot-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: specpilot.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:31:00 2027 GMT\n  hsts: false\ndomains:\n- domain: specpilot.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/specpilot-dev/security/specpilot-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- API Development
- Specification-Driven Development
- AI Integration
- Open Source
- Low-Code
---

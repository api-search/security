---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: atlasgrid.ai
  spf: true
hosts:
- cert_expires: Jan 13 16:33:56 2027 GMT
  host: atlasgrid.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AtlasGrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AtlasGrid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AtlasGrid
provider_slug: atlasgrid
slug: atlasgrid-domain-security
source_filename: atlasgrid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atlasgrid.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 16:33:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: atlasgrid.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atlasgrid/security/atlasgrid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile Analytics
- Product Analytics
- Artificial Intelligence
- AI Agents
- Mobile App
- UX Design
- Y Combinator
---

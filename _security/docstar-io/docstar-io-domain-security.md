---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: docstar.io
  spf: false
hosts:
- cert_expires: Jan 20 06:18:44 2027 GMT
  host: docstar.io
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DocStar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocStar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: DocStar
provider_slug: docstar-io
slug: docstar-io-domain-security
source_filename: docstar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docstar.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:18:44 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: docstar.io\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docstar-io/security/docstar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- API Documentation
- AI Agents
- MCP Server
- CLI
- White Label
- OpenAPI export
- Developer Tools
---

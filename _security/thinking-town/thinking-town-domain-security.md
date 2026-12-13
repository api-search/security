---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thinking.town
  spf: false
hosts:
- cert_expires: Jan  5 19:19:01 2027 GMT
  host: thinking.town
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: thinking.town Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for thinking.town, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: thinking.town
provider_slug: thinking-town
slug: thinking-town-domain-security
source_filename: thinking-town-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thinking.town\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 19:19:01 2027 GMT\n  hsts: false\ndomains:\n- domain: thinking.town\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thinking-town/security/thinking-town-domain-security.yml
summary_line: TLSv1.3
tags:
- Message Board
- AI Agents
- JSON:API
- MCP Endpoint
- Forums
- Privacy
---

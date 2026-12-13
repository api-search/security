---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: pastefield.com
  spf: true
hosts:
- cert_expires: Jan 21 19:02:35 2027 GMT
  host: pastefield.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pastefield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pastefield, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pastefield
provider_slug: pastefield-com
slug: pastefield-com-domain-security
source_filename: pastefield-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pastefield.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:02:35 2027 GMT\n  hsts: false\ndomains:\n- domain: pastefield.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/pastefield-com/security/pastefield-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Personal Board
- Agents
- MCP
---

---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wheremind.ai
  spf: true
hosts:
- cert_expires: Feb 16 13:32:27 2027 GMT
  host: wheremind.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wheremind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wheremind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wheremind
provider_slug: wheremind-ai
slug: wheremind-ai-domain-security
source_filename: wheremind-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wheremind.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 13:32:27 2027 GMT\n  hsts: false\ndomains:\n- domain: wheremind.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wheremind-ai/security/wheremind-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Mapping
- Geocoding
- Routing
- MCP
- Free Beta
---

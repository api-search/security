---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: relaymcp.app
  spf: true
hosts:
- cert_expires: Jan 11 04:30:56 2027 GMT
  host: relaymcp.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RelayMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RelayMCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RelayMCP
provider_slug: relaymcp-app
slug: relaymcp-app-domain-security
source_filename: relaymcp-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relaymcp.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 04:30:56 2027 GMT\n  hsts: false\ndomains:\n- domain: relaymcp.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relaymcp-app/security/relaymcp-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- WhatsApp
- Privacy
- MCP
- Personal Assistant
---

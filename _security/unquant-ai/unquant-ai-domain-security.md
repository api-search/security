---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: unquant.ai
  spf: false
hosts:
- cert_expires: Feb 22 02:17:35 2027 GMT
  host: unquant.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unquant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unquant, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Unquant
provider_slug: unquant-ai
slug: unquant-ai-domain-security
source_filename: unquant-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unquant.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:17:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unquant.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unquant-ai/security/unquant-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Data
- AI Agents
- Market Data
- MCP
---

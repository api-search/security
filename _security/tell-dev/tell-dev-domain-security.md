---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tell.dev
  spf: false
hosts:
- cert_expires: Jan 26 06:12:11 2027 GMT
  host: tell.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: tell.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tell.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: tell.dev
provider_slug: tell-dev
slug: tell-dev-domain-security
source_filename: tell-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tell.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 06:12:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tell.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tell-dev/security/tell-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Communications
- Agents
- MCP
- Self-Hosted
---

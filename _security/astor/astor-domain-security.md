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
  domain: astor.app
  spf: true
hosts:
- cert_expires: Jan 18 17:51:35 2027 GMT
  host: astor.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Astor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Astor
provider_slug: astor
slug: astor-domain-security
source_filename: astor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astor.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 17:51:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: astor.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astor/security/astor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Investing
- Personal Finance
- Wealth Management
- AI Agents
- MCP
- Portfolio Analytics
- Fintech
---

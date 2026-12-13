---
api_specs:
- filename: smartfin-fyi-mcp.json
  format: json
  label: SmartFin MCP
  slug: smartfin-mcp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartfin-fyi/openapi/smartfin-fyi-mcp.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: smartfin.fyi
  spf: true
hosts:
- cert_expires: Jan 31 19:11:13 2027 GMT
  host: smartfin.fyi
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SmartFin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartFin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SmartFin
provider_slug: smartfin-fyi
slug: smartfin-fyi-domain-security
source_filename: smartfin-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartfin.fyi\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:11:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smartfin.fyi\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartfin-fyi/security/smartfin-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Tools
- Calculators
- Stocks
- Free
---

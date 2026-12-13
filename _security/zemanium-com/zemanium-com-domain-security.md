---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: zemanium.com
  spf: true
hosts:
- cert_expires: Mar  1 13:34:14 2027 GMT
  host: zemanium.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zemanium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zemanium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zemanium
provider_slug: zemanium-com
slug: zemanium-com-domain-security
source_filename: zemanium-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zemanium.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:34:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zemanium.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zemanium-com/security/zemanium-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Geothermal
- Energy
- Forecasting
- Open Data
- MCP
---

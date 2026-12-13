---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: arenaphysica.com
  spf: true
hosts:
- cert_expires: Feb 25 07:06:32 2027 GMT
  host: arenaphysica.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:23:47 2027 GMT
  host: www.arenaphysica.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Arena AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arena AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Arena AI
provider_slug: arena-ai
slug: arena-ai-domain-security
source_filename: arena-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arenaphysica.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:06:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.arenaphysica.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:23:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: arenaphysica.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arena-ai/security/arena-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise Saas
- Artificial Intelligence
- Hardware Engineering
- Radio Frequency
- Electromagnetics
- MCP
- Applied Research
- Semiconductors
- Enterprise
- Data
- Analytics
---

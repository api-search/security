---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: junipersquare.com
  spf: true
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: junipersquare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 04:54:34 2027 GMT
  host: www.junipersquare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 07:02:06 2027 GMT
  host: api.junipersquare.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Juniper Square Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Juniper Square, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Juniper Square
provider_slug: junipersquare
slug: junipersquare-domain-security
source_filename: junipersquare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: junipersquare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.junipersquare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:54:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.junipersquare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:02:06 2027 GMT\n  hsts: null\ndomains:\n- domain: junipersquare.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/junipersquare/security/junipersquare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Investment Management
- Private Markets
- Fund Administration
- Fund Accounting
- Commercial Real Estate
- Private Equity
- Investor Relations
- MCP
- AI Agents
---

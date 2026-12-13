---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: glp1prices.co
  spf: false
hosts:
- cert_expires: Feb 24 07:49:50 2027 GMT
  host: glp1prices.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GLP1Prices.co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GLP1Prices.co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: GLP1Prices.co
provider_slug: glp1prices
slug: glp1prices-domain-security
source_filename: glp1prices-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glp1prices.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:49:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: glp1prices.co\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glp1prices/security/glp1prices-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Pricing
- Pharmaceuticals
- Data
---

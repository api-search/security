---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: alt-x.co
  spf: false
hosts:
- cert_expires: Feb 27 09:42:34 2027 GMT
  host: www.alt-x.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alt-X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alt-X, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Alt-X
provider_slug: alt-x
slug: alt-x-domain-security
source_filename: alt-x-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alt-x.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:42:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: alt-x.co\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alt-x/security/alt-x-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Financial Services
- Private Markets
- Pre-IPO
- Trading
- Excel Add-In
- Artificial Intelligence
- Financial Modeling
---

---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: getrally.com
  spf: true
hosts:
- cert_expires: Mar  1 05:47:24 2027 GMT
  host: www.getrally.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rally Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rally, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rally
provider_slug: getrally-com
slug: getrally-com-domain-security
source_filename: getrally-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getrally.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:47:24 2027 GMT\n  hsts: null\ndomains:\n- domain: getrally.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getrally-com/security/getrally-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Business Cards
- Expense Management
- Fintech
- Fuel Cards
- Payments
- Fleet Management
---

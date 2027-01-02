---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: alta.finance
  spf: true
hosts:
- cert_expires: Feb  4 00:33:10 2027 GMT
  host: alta.finance
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Alta
provider_slug: alta-finance
slug: alta-finance-domain-security
source_filename: alta-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alta.finance\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:33:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: alta.finance\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alta-finance/security/alta-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Tokenization
- Payments
- Cross-Border Payments
- Foreign Exchange
- Treasury Management
- Compliance
- Fintech
---

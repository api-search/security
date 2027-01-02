---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: exponent.finance
  spf: false
hosts:
- cert_expires: Jan 26 13:14:56 2027 GMT
  host: www.exponent.finance
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Exponent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exponent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Exponent
provider_slug: exponent
slug: exponent-domain-security
source_filename: exponent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exponent.finance\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 13:14:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: exponent.finance\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exponent/security/exponent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- DeFi
- Solana
- Yield Trading
- Interest Rates
- Blockchain
- Cryptocurrency
- Market Data
---

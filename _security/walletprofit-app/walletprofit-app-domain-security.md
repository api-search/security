---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: walletprofit.app
  spf: true
hosts:
- cert_expires: Feb  3 10:36:15 2027 GMT
  host: walletprofit.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wallet Profit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wallet Profit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Wallet Profit
provider_slug: walletprofit-app
slug: walletprofit-app-domain-security
source_filename: walletprofit-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: walletprofit.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 10:36:15 2027 GMT\n  hsts: false\ndomains:\n- domain: walletprofit.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/walletprofit-app/security/walletprofit-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Cryptocurrency
- Portfolio
- Optimizer
- Yield
- Multi-Chain
---

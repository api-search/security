---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: ruletrade.jp
  spf: false
hosts:
- cert_expires: Jan 20 11:55:31 2027 GMT
  host: ruletrade.jp
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RULE TRADE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RULE TRADE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: RULE TRADE
provider_slug: ruletrade-jp
slug: ruletrade-jp-domain-security
source_filename: ruletrade-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ruletrade.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:55:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ruletrade.jp\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ruletrade-jp/security/ruletrade-jp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Investing
- Stock Market
- Japan
- Education
---

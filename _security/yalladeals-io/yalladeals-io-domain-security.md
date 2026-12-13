---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: yalladeals.io
  spf: true
hosts:
- cert_expires: Feb  7 18:44:29 2027 GMT
  host: yalladeals.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YallaDeals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YallaDeals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: YallaDeals
provider_slug: yalladeals-io
slug: yalladeals-io-domain-security
source_filename: yalladeals-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yalladeals.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:44:29 2027 GMT\n  hsts: false\ndomains:\n- domain: yalladeals.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yalladeals-io/security/yalladeals-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Price Comparison
- United Arab Emirates
- Affiliates
- Retail
---

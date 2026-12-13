---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - http/1.1
      target: propfirmdiscount.com
    published: true
  dnssec: true
  domain: propfirmdiscount.com
  spf: true
hosts:
- cert_expires: Jan  6 14:23:47 2027 GMT
  host: propfirmdiscount.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prop Firm Discount Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prop Firm Discount, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Prop Firm Discount
provider_slug: propfirmdiscount-com
slug: propfirmdiscount-com-domain-security
source_filename: propfirmdiscount-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propfirmdiscount.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 14:23:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: propfirmdiscount.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: propfirmdiscount.com\n      alpn:\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/propfirmdiscount-com/security/propfirmdiscount-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Finance
- Trading
- Discounts
- Prop Firms
---

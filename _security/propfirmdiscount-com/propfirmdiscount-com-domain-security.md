---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - http/1.1
      target: propfirmdiscount.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: propfirmdiscount.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 15:24:41 2027 GMT
  host: propfirmdiscount.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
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
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propfirmdiscount.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 15:24:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: propfirmdiscount.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: propfirmdiscount.com\n      alpn:\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/propfirmdiscount-com/security/propfirmdiscount-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Finance
- Trading
- Discounts
- Prop Firms
---

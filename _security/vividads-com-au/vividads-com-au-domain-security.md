---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vividads.com.au
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Feb 25 11:24:12 2027 GMT
  host: www.vividads.com.au
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 13:13:03 2027 GMT
  host: vividads.com.au
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vivid Ads Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vivid Ads, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vivid Ads
provider_slug: vividads-com-au
slug: vividads-com-au-domain-security
source_filename: vividads-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vividads.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:24:12 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: vividads.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:13:03 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: vividads.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vividads-com-au/security/vividads-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Signage
- Printing
- Custom Signs
- Australia
- E-Commerce
---

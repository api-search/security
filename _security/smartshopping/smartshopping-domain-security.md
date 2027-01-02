---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartshopping.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  7 13:35:36 2027 GMT
  host: www.smartshopping.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Smartshopping Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smartshopping, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Smartshopping
provider_slug: smartshopping
slug: smartshopping-domain-security
source_filename: smartshopping-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartshopping.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 13:35:36 2027 GMT\n  hsts: false\ndomains:\n- domain: smartshopping.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartshopping/security/smartshopping-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- SDK
- Affiliate Marketing
- Checkout Optimization
---

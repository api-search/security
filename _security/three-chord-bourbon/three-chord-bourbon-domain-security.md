---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: threechordbourbon.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 18:01:47 2027 GMT
  host: threechordbourbon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Three Chord Bourbon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Three Chord Bourbon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Three Chord Bourbon
provider_slug: three-chord-bourbon
slug: three-chord-bourbon-domain-security
source_filename: three-chord-bourbon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: threechordbourbon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:01:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: threechordbourbon.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/three-chord-bourbon/security/three-chord-bourbon-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Consumer Packaged Goods
- Food and Beverage
- Alcoholic Beverages
- Whiskey
- Bourbon
- Spirits
- Retail
- E-Commerce
- Direct to Consumer
---

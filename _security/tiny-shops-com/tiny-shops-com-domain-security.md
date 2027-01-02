---
api_specs:
- filename: tiny-shops-com-openapi-generated.yml
  format: yaml
  label: Tiny Shops API
  slug: tiny-shops-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiny-shops-com/openapi/_ae-authored/tiny-shops-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tiny-shops.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 11:47:44 2027 GMT
  host: tiny-shops.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tiny Shops Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiny Shops, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Tiny Shops
provider_slug: tiny-shops-com
slug: tiny-shops-com-domain-security
source_filename: tiny-shops-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tiny-shops.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:47:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tiny-shops.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiny-shops-com/security/tiny-shops-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Telegram
- Digital Goods
- Payments
- Marketplace
---

---
api_specs:
- filename: hasfiyat-fiyatlar-api-openapi.yml
  format: yaml
  label: Hasfiyat Fiyatlar API
  slug: hasfiyat-fiyatlar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasfiyat/openapi/hasfiyat-fiyatlar-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hasfiyat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 10:42:48 2027 GMT
  host: hasfiyat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 01:32:25 2027 GMT
  host: api.hasfiyat.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hasfiyat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hasfiyat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hasfiyat
provider_slug: hasfiyat
slug: hasfiyat-domain-security
source_filename: hasfiyat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hasfiyat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 10:42:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hasfiyat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:32:25 2027 GMT\n  hsts: false\ndomains:\n- domain: hasfiyat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hasfiyat/security/hasfiyat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Jewelry
- Software
- Pricing
- Management
---

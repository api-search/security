---
api_specs:
- filename: shopsavvy-com-api-openapi.json
  format: json
  label: ShopSavvy Data API API
  slug: shopsavvy-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopsavvy-com/openapi/_original/shopsavvy-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shopsavvy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 11 17:28:40 2027 GMT
  host: shopsavvy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 05:45:09 2027 GMT
  host: api.shopsavvy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Monolith Technologies, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monolith Technologies, Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Monolith Technologies, Inc.
provider_slug: shopsavvy-com
slug: shopsavvy-com-domain-security
source_filename: shopsavvy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopsavvy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:28:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shopsavvy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 05:45:09 2027 GMT\n  hsts: null\ndomains:\n- domain: shopsavvy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopsavvy-com/security/shopsavvy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---

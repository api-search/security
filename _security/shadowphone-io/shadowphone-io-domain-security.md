---
api_specs:
- filename: shadowphone-io-openapi-generated.yml
  format: yaml
  label: ShadowPhone API
  slug: shadowphone-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shadowphone-io/openapi/_ae-authored/shadowphone-io-openapi-generated.yml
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
  domain: shadowphone.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 06:11:45 2027 GMT
  host: shadowphone.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 12:40:05 2027 GMT
  host: www.shadowphone.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ShadowPhone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShadowPhone, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ShadowPhone
provider_slug: shadowphone-io
slug: shadowphone-io-domain-security
source_filename: shadowphone-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shadowphone.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 06:11:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.shadowphone.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:40:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shadowphone.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shadowphone-io/security/shadowphone-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Phone Farm
- Instagram Automation
- GrapheneOS
- Mobile Automation
- Software-as-a-Service
---

---
api_specs:
- filename: pagefully-com-openapi-generated.yml
  format: yaml
  label: Pagefully API
  slug: pagefully-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagefully-com/openapi/_ae-authored/pagefully-com-openapi-generated.yml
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
  domain: pagefully.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 23:17:42 2027 GMT
  host: pagefully.com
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
name: Pagefully Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pagefully, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pagefully
provider_slug: pagefully-com
slug: pagefully-com-domain-security
source_filename: pagefully-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagefully.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:17:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pagefully.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagefully-com/security/pagefully-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mobile
- App Store
- Marketing
- iOS
- Custom Pages
---

---
api_specs:
- filename: gotenberg-openapi-generated.yml
  format: yaml
  label: Gotenberg API
  slug: gotenberg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gotenberg/openapi/_ae-authored/gotenberg-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gotenberg.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 17:10:22 2027 GMT
  host: gotenberg.dev
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 14:57:11 2027 GMT
  host: demo.gotenberg.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Gotenberg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gotenberg, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Gotenberg
provider_slug: gotenberg
slug: gotenberg-domain-security
source_filename: gotenberg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gotenberg.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:10:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: demo.gotenberg.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:57:11 2027 GMT\n  hsts: null\ndomains:\n- domain: gotenberg.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gotenberg/security/gotenberg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- PDF
- Docker
- Conversion
- Open Source
---

---
api_specs:
- filename: datronis-com-openapi-generated.yml
  format: yaml
  label: Datronis API
  slug: datronis-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datronis-com/openapi/_ae-authored/datronis-com-openapi-generated.yml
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
  domain: datronis.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 21:35:27 2027 GMT
  host: datronis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 21:35:27 2027 GMT
  host: api.datronis.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Datronis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datronis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Datronis
provider_slug: datronis-com
slug: datronis-com-domain-security
source_filename: datronis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datronis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:35:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.datronis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:35:27 2027 GMT\n  hsts: false\ndomains:\n- domain: datronis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datronis-com/security/datronis-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Remote Work
- Payments
- Tools
- Job
- Multilingual
---

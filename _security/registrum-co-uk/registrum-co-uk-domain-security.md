---
api_specs:
- filename: registrum-co-uk-openapi.json
  format: json
  label: Registrum API
  slug: registrum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/registrum-co-uk/openapi/registrum-co-uk-openapi.json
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
  domain: registrum.co.uk
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 17:51:42 2027 GMT
  host: registrum.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 19:29:19 2027 GMT
  host: api.registrum.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Registrum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Registrum, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Registrum
provider_slug: registrum-co-uk
slug: registrum-co-uk-domain-security
source_filename: registrum-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: registrum.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:51:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.registrum.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:29:19 2027 GMT\n  hsts: null\ndomains:\n- domain: registrum.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/registrum-co-uk/security/registrum-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Companies House
- Financial Data
- JSON:API
- United Kingdom
- Business Intelligence
---

---
api_specs:
- filename: recoverytlv-co-il-api-openapi.json
  format: json
  label: Recovery TLV Static Clinical Data API API
  slug: recovery-tlv-static-clinical-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recoverytlv-co-il/openapi/_original/recoverytlv-co-il-api-openapi.json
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
  domain: recoverytlv.co.il
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 14:37:11 2027 GMT
  host: recoverytlv.co.il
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
name: Recovery TLV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recovery TLV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Recovery TLV
provider_slug: recoverytlv-co-il
slug: recoverytlv-co-il-domain-security
source_filename: recoverytlv-co-il-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recoverytlv.co.il\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 14:37:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: recoverytlv.co.il\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recoverytlv-co-il/security/recoverytlv-co-il-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Physiotherapy
- Rehabilitation
- Tel-Aviv
---

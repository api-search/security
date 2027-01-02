---
api_specs:
- filename: strutterai-com-openapi-generated.yml
  format: yaml
  label: Strutter AI API
  slug: strutterai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strutterai-com/openapi/_ae-authored/strutterai-com-openapi-generated.yml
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
  domain: strutterai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 07:39:24 2027 GMT
  host: strutterai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 13:22:39 2027 GMT
  host: rfp.strutterai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Strutter AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strutter AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Strutter AI
provider_slug: strutterai-com
slug: strutterai-com-domain-security
source_filename: strutterai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: strutterai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:39:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: rfp.strutterai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 13:22:39 2027 GMT\n  hsts: null\ndomains:\n- domain: strutterai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strutterai-com/security/strutterai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- RFP Management
- Artificial Intelligence
- Procurement
- Data Integration
---

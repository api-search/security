---
api_specs:
- filename: lawtoolbox-openapi-generated.yml
  format: yaml
  label: LawToolBox API
  slug: lawtoolbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawtoolbox/openapi/_ae-authored/lawtoolbox-openapi-generated.yml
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
  domain: lawtoolbox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - openai
  - twilio
hosts:
- cert_expires: Feb 10 05:05:13 2027 GMT
  host: lawtoolbox.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  5 02:57:47 2027 GMT
  host: api.lawtoolbox.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LawToolBox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LawToolBox, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LawToolBox
provider_slug: lawtoolbox
slug: lawtoolbox-domain-security
source_filename: lawtoolbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lawtoolbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:05:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lawtoolbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  5 02:57:47 2027 GMT\n  hsts: false\ndomains:\n- domain: lawtoolbox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - openai\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lawtoolbox/security/lawtoolbox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal Tech
- Calendar
- Matter Management
- Microsoft 365
- Integration
---

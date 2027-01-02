---
api_specs:
- filename: theremotesuite-com-openapi-generated.yml
  format: yaml
  label: The Remote Suite API
  slug: theremotesuite-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theremotesuite-com/openapi/_ae-authored/theremotesuite-com-openapi-generated.yml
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
  domain: theremotesuite.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 04:13:54 2027 GMT
  host: www.theremotesuite.com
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
name: The Remote Suite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Remote Suite, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: The Remote Suite
provider_slug: theremotesuite-com
slug: theremotesuite-com-domain-security
source_filename: theremotesuite-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.theremotesuite.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:13:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: theremotesuite.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theremotesuite-com/security/theremotesuite-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employee Recognition
- Remote Work
- Team Engagement
- Culture
- Software-as-a-Service
---

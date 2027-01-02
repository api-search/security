---
api_specs:
- filename: facts402-com-api-openapi.json
  format: json
  label: Base Token Check Api API
  slug: base-token-check-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facts402-com/openapi/_original/facts402-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: facts402.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: facts402.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Base Memecoin Guard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Base Memecoin Guard, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Base Memecoin Guard
provider_slug: facts402-com
slug: facts402-com-domain-security
source_filename: facts402-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: facts402.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: facts402.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/facts402-com/security/facts402-com-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---

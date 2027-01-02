---
api_specs:
- filename: pastesheet-com-openapi-generated.yml
  format: yaml
  label: pastesheet-com API
  slug: pastesheet-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pastesheet-com/openapi/_ae-authored/pastesheet-com-openapi-generated.yml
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
  domain: pastesheet.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: pastesheet.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pastesheet-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pastesheet-com, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pastesheet-com
provider_slug: pastesheet-com
slug: pastesheet-com-domain-security
source_filename: pastesheet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pastesheet.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pastesheet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pastesheet-com/security/pastesheet-com-domain-security.yml
summary_line: DMARC
tags:
- Company
- Google Sheets
- No-Code
- Artificial Intelligence
---

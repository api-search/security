---
api_specs:
- filename: hispanic-legacy-com-api-openapi.json
  format: json
  label: Hispanic Legacy — read API API
  slug: hispanic-legacy-read-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hispanic-legacy-com/openapi/_original/hispanic-legacy-com-api-openapi.json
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
  domain: hispanic-legacy.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 15 22:15:46 2027 GMT
  host: hispanic-legacy.com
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
name: Hispanic Legacy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hispanic Legacy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Hispanic Legacy
provider_slug: hispanic-legacy-com
slug: hispanic-legacy-com-domain-security
source_filename: hispanic-legacy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hispanic-legacy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 22:15:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hispanic-legacy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hispanic-legacy-com/security/hispanic-legacy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- History
- Spain
- Science
- Culture
- Knowledge
---

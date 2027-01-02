---
api_specs:
- filename: appdropper-io-openapi-generated.yml
  format: yaml
  label: App Dropper REST API
  slug: app-dropper-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdropper-io/openapi/_ae-authored/appdropper-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appdropper.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 06:24:51 2027 GMT
  host: appdropper.io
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
name: App Dropper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for App Dropper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: App Dropper
provider_slug: appdropper-io
slug: appdropper-io-domain-security
source_filename: appdropper-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appdropper.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 06:24:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: appdropper.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appdropper-io/security/appdropper-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile App Distribution
- Beta Testing
- CI/CD
- Developer Tools
- MCP
- Android
- iOS
---

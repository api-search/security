---
api_specs:
- filename: peptidelibrary-app-openapi-generated.yml
  format: yaml
  label: peptidelibrary-app API
  slug: peptidelibrary-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidelibrary-app/openapi/_ae-authored/peptidelibrary-app-openapi-generated.yml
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
  domain: peptidelibrary.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 11:16:05 2027 GMT
  host: peptidelibrary.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 11:16:05 2027 GMT
  host: api.peptidelibrary.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: peptidelibrary-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for peptidelibrary-app, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: peptidelibrary-app
provider_slug: peptidelibrary-app
slug: peptidelibrary-app-domain-security
source_filename: peptidelibrary-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peptidelibrary.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:16:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.peptidelibrary.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:16:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peptidelibrary.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peptidelibrary-app/security/peptidelibrary-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Peptide Research
- Vendor Comparison
- Research Tools
- Inventory
---

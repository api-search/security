---
api_specs:
- filename: frazzlecrm-com-openapi-generated.yml
  format: yaml
  label: FrazzleCRM API
  slug: frazzlecrm-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frazzlecrm-com/openapi/_ae-authored/frazzlecrm-com-openapi-generated.yml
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
  domain: frazzlecrm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 14:04:33 2027 GMT
  host: www.frazzlecrm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  7 14:04:51 2027 GMT
  host: app.frazzlecrm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FrazzleCRM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FrazzleCRM, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FrazzleCRM
provider_slug: frazzlecrm-com
slug: frazzlecrm-com-domain-security
source_filename: frazzlecrm-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.frazzlecrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 14:04:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.frazzlecrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 14:04:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: frazzlecrm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frazzlecrm-com/security/frazzlecrm-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- CRM
- Automation
- Artificial Intelligence
- Software-as-a-Service
---

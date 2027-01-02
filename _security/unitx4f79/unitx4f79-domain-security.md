---
api_specs:
- filename: unitx4f79-openapi-generated.yml
  format: yaml
  label: UnitX API
  slug: unitx4f79-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitx4f79/openapi/_ae-authored/unitx4f79-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unitxlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Feb  5 23:50:44 2027 GMT
  host: www.unitxlabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UnitX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UnitX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UnitX
provider_slug: unitx4f79
slug: unitx4f79-domain-security
source_filename: unitx4f79-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unitxlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:50:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unitxlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unitx4f79/security/unitx4f79-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Manufacturing
- Visual Inspection
- Computer Vision
- Quality Control
---

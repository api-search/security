---
api_specs:
- filename: affitor-com-tracking-api-openapi.yml
  format: yaml
  label: Affitor Tracking API
  slug: affitor-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affitor-com/openapi/affitor-com-tracking-api-openapi.yml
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
  domain: affitor.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 15:20:31 2027 GMT
  host: affitor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 08:06:08 2027 GMT
  host: api.affitor.com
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
name: Affitor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Affitor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Affitor
provider_slug: affitor-com
slug: affitor-com-domain-security
source_filename: affitor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: affitor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:20:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.affitor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:06:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: affitor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affitor-com/security/affitor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Affiliates
- Software-as-a-Service
- Artificial Intelligence
- Marketing
- Affiliate Network
---

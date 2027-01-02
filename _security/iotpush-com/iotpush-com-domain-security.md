---
api_specs:
- filename: iotpush-com-openapi-generated.yml
  format: yaml
  label: iotPush API
  slug: iotpush-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iotpush-com/openapi/_ae-authored/iotpush-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iotpush.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 12:09:39 2027 GMT
  host: iotpush.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 03:12:32 2027 GMT
  host: www.iotpush.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: iotPush Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iotPush, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: iotPush
provider_slug: iotpush-com
slug: iotpush-com-domain-security
source_filename: iotpush-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iotpush.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:09:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.iotpush.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 03:12:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: iotpush.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iotpush-com/security/iotpush-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Notification
- AI Agents
- Webhook
- Developer Tools
---

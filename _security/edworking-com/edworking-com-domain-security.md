---
api_specs:
- filename: edworking-com-openapi-generated.yml
  format: yaml
  label: edworking-com API
  slug: edworking-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edworking-com/openapi/_ae-authored/edworking-com-openapi-generated.yml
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
  domain: edworking.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: true
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  2 15:06:27 2027 GMT
  host: edworking.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 05:29:45 2027 GMT
  host: gateway.edworking.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 15:06:27 2027 GMT
  host: help.edworking.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: edworking-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for edworking-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: edworking-com
provider_slug: edworking-com
slug: edworking-com-domain-security
source_filename: edworking-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edworking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:06:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gateway.edworking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 05:29:45 2027 GMT\n  hsts: null\n- host: help.edworking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:06:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: edworking.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edworking-com/security/edworking-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Productivity
- Workspace
- Artificial Intelligence
- Task Management
---

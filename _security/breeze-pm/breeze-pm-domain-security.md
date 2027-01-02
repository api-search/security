---
api_specs:
- filename: breeze-pm-openapi-generated.yml
  format: yaml
  label: breeze-pm API
  slug: breeze-pm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-pm/openapi/_ae-authored/breeze-pm-openapi-generated.yml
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
  domain: breeze.pm
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 07:13:11 2027 GMT
  host: breeze.pm
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 07:43:13 2027 GMT
  host: www.breeze.pm
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 04:08:22 2027 GMT
  host: api.breeze.pm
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
name: breeze-pm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for breeze-pm, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: breeze-pm
provider_slug: breeze-pm
slug: breeze-pm-domain-security
source_filename: breeze-pm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: breeze.pm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:13:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.breeze.pm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:43:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.breeze.pm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:08:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: breeze.pm\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/breeze-pm/security/breeze-pm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Task Management
- Time Tracking
- Kanban
- Remote Work
---

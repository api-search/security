---
api_specs:
- filename: postpone-app-discovery-api-openapi.yml
  format: yaml
  label: Postpone Discovery API
  slug: postpone-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpone-app/openapi/postpone-app-discovery-api-openapi.yml
- filename: postpone-app-documentation-api-openapi.yml
  format: yaml
  label: Postpone Documentation API
  slug: postpone-app-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpone-app/openapi/postpone-app-documentation-api-openapi.yml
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
  domain: postpone.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: postpone.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 08:06:25 2027 GMT
  host: help.postpone.app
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
name: Postpone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Postpone, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Postpone
provider_slug: postpone-app
slug: postpone-app-domain-security
source_filename: postpone-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postpone.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.postpone.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:06:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: postpone.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postpone-app/security/postpone-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Scheduling
- Artificial Intelligence
- Collaboration
- Marketing
---

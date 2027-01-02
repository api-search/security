---
api_specs:
- filename: macroscope-workspaces-api-openapi.yml
  format: yaml
  label: Macroscope Workspaces API
  slug: macroscope-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroscope/openapi/macroscope-workspaces-api-openapi.yml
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
  domain: macroscope.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  4 00:21:55 2027 GMT
  host: www.macroscope.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 10:58:52 2027 GMT
  host: docs.macroscope.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 00:25:17 2027 GMT
  host: hooks.macroscope.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Macroscope Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Macroscope, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Macroscope
provider_slug: macroscope
slug: macroscope-domain-security
source_filename: macroscope-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.macroscope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 00:21:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.macroscope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 10:58:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: hooks.macroscope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 00:25:17 2027 GMT\n  hsts: null\ndomains:\n- domain: macroscope.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/macroscope/security/macroscope-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Code Review
- Code Intelligence
- Developer Tools
- Pull Requests
- Agents
- Webhook
- DevOps
---

---
api_specs:
- filename: darwinbox-apis
  format: yaml
  label: Darwinbox API
  slug: darwinbox-api
  spec_type: Postman
  url: https://www.postman.com/darwinbox-api/darwinbox-integration-team-s-public-workspace/documentation/ej5mbuh/darwinbox-apis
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
  domain: darwinbox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - postman
  - zoom
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: darwinbox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  2 00:15:17 2027 GMT
  host: api-docs.darwinbox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 08:47:41 2027 GMT
  host: api.darwinbox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Darwinbox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Darwinbox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Darwinbox
provider_slug: darwinbox
slug: darwinbox-domain-security
source_filename: darwinbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: darwinbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.darwinbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:15:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.darwinbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:47:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: darwinbox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/darwinbox/security/darwinbox-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- HRMS
- Human Resources
- Payroll
- Recruiting
- Performance Management
- Attendance
- Workforce Analytics
- Enterprise
- HCM
---

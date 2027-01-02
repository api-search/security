---
api_specs:
- filename: printandmailcompany-com-api-openapi.json
  format: json
  label: Print and Mail Company API API
  slug: print-and-mail-company-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printandmailcompany-com/openapi/_original/printandmailcompany-com-api-openapi.json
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
  domain: printandmailcompany.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 06:07:53 2027 GMT
  host: printandmailcompany.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Print and Mail Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Print and Mail Company, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Print and Mail Company
provider_slug: printandmailcompany-com
slug: printandmailcompany-com-domain-security
source_filename: printandmailcompany-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: printandmailcompany.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:07:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: printandmailcompany.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/printandmailcompany-com/security/printandmailcompany-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Print
- Mail
- International
---

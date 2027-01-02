---
api_specs:
- filename: budgeyapp-com-openapi-generated.yml
  format: yaml
  label: Budgey API
  slug: budgeyapp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budgeyapp-com/openapi/_ae-authored/budgeyapp-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: budgeyapp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 23:43:10 2027 GMT
  host: budgeyapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 10:24:33 2027 GMT
  host: www.budgeyapp.com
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
name: Budgey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Budgey, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Budgey
provider_slug: budgeyapp-com
slug: budgeyapp-com-domain-security
source_filename: budgeyapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: budgeyapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:43:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.budgeyapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:24:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: budgeyapp.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/budgeyapp-com/security/budgeyapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Budgeting
- Finance
- Personal Finance
- AI Agents
---

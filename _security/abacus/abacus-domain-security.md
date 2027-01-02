---
api_specs:
- filename: abacus-authentication-api-openapi.yml
  format: yaml
  label: Abacus Authentication API
  slug: abacus-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacus/openapi/abacus-authentication-api-openapi.yml
- filename: abacus-expenses-api-openapi.yml
  format: yaml
  label: Abacus Expenses API
  slug: abacus-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacus/openapi/abacus-expenses-api-openapi.yml
- filename: abacus-members-api-openapi.yml
  format: yaml
  label: Abacus Members API
  slug: abacus-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacus/openapi/abacus-members-api-openapi.yml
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
  domain: abacus.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jun 18 01:11:38 2027 GMT
  host: www.abacus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 28 12:18:35 2027 GMT
  host: support.abacus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.abacus.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Abacus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abacus, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Abacus
provider_slug: abacus
slug: abacus-domain-security
source_filename: abacus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abacus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 18 01:11:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.abacus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:18:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.abacus.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: abacus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abacus/security/abacus-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Accounting
- Expense Management
- Finance
- Reimbursement
---

---
api_specs:
- filename: rhumbix-batch-export-api-openapi.yml
  format: yaml
  label: Rhumbix Batch Export API
  slug: rhumbix-batch-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhumbix/openapi/rhumbix-batch-export-api-openapi.yml
- filename: rhumbix-batch-import-api-openapi.yml
  format: yaml
  label: Rhumbix Batch Import API
  slug: rhumbix-batch-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhumbix/openapi/rhumbix-batch-import-api-openapi.yml
- filename: rhumbix-cors-api-openapi.yml
  format: yaml
  label: Rhumbix CORS API
  slug: rhumbix-cors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhumbix/openapi/rhumbix-cors-api-openapi.yml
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
  domain: rhumbix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 01:30:12 2027 GMT
  host: www.rhumbix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: async-api.rhumbix.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rhumbix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rhumbix, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rhumbix
provider_slug: rhumbix
slug: rhumbix-domain-security
source_filename: rhumbix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rhumbix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:30:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: async-api.rhumbix.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rhumbix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rhumbix/security/rhumbix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Application
- Construction
- Construction Technology
- Workforce Management
- Timekeeping
- Payroll
- Field Data Collection
- Project Management
- Job Costing
- Integration
- REST API
---

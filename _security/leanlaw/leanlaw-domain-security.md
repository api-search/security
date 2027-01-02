---
api_specs:
- filename: leanlaw-client-api-openapi.yml
  format: yaml
  label: LeanLaw Client API
  slug: leanlaw-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-client-api-openapi.yml
- filename: leanlaw-codes-api-openapi.yml
  format: yaml
  label: LeanLaw Codes API
  slug: leanlaw-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-codes-api-openapi.yml
- filename: leanlaw-expense-api-openapi.yml
  format: yaml
  label: LeanLaw Expense API
  slug: leanlaw-expense-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-expense-api-openapi.yml
- filename: leanlaw-fixedfee-api-openapi.yml
  format: yaml
  label: LeanLaw Fixed Fee API
  slug: leanlaw-fixedfee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-fixedfee-api-openapi.yml
- filename: leanlaw-invoice-api-openapi.yml
  format: yaml
  label: LeanLaw Invoice API
  slug: leanlaw-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-invoice-api-openapi.yml
- filename: leanlaw-matter-api-openapi.yml
  format: yaml
  label: LeanLaw Matter API
  slug: leanlaw-matter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-matter-api-openapi.yml
- filename: leanlaw-practicearea-api-openapi.yml
  format: yaml
  label: LeanLaw Practice Area API
  slug: leanlaw-practicearea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-practicearea-api-openapi.yml
- filename: leanlaw-user-api-openapi.yml
  format: yaml
  label: LeanLaw User API
  slug: leanlaw-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-user-api-openapi.yml
- filename: leanlaw-custom-field-api-openapi.yml
  format: yaml
  label: LeanLaw Custom Field API
  slug: leanlaw-custom-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-custom-field-api-openapi.yml
- filename: leanlaw-time-entry-api-openapi.yml
  format: yaml
  label: LeanLaw Time entry API
  slug: leanlaw-time-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanlaw/openapi/leanlaw-time-entry-api-openapi.yml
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
  domain: leanlaw.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leanlaw.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  3 19:11:49 2027 GMT
  host: www.leanlaw.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 14:57:48 2027 GMT
  host: platform.leanlaw.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 02:54:35 2027 GMT
  host: api.leanlaw.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LeanLaw Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeanLaw, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LeanLaw
provider_slug: leanlaw
slug: leanlaw-domain-security
source_filename: leanlaw-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leanlaw.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:11:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: platform.leanlaw.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:57:48 2027 GMT\n  hsts: false\n- host: api.leanlaw.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 02:54:35 2027 GMT\n  hsts: null\ndomains:\n- domain: leanlaw.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: leanlaw.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leanlaw/security/leanlaw-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal
- Legal Billing
- Law Firms
- Time Tracking
- Billing
- Invoicing
- Accounting
- Trust Accounting
- Practice Management
- QuickBooks
- Payments
- Legal Tech
- Software-as-a-Service
---

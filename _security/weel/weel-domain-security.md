---
api_specs:
- filename: weel-accounting-codes-api-openapi.yml
  format: yaml
  label: Weel Accounting Codes API
  slug: weel-accounting-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-accounting-codes-api-openapi.yml
- filename: weel-budget-members-api-openapi.yml
  format: yaml
  label: Weel Budget Members API
  slug: weel-budget-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-budget-members-api-openapi.yml
- filename: weel-budget-owners-api-openapi.yml
  format: yaml
  label: Weel Budget Owners API
  slug: weel-budget-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-budget-owners-api-openapi.yml
- filename: weel-budget-topups-api-openapi.yml
  format: yaml
  label: Weel Budget Topups API
  slug: weel-budget-topups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-budget-topups-api-openapi.yml
- filename: weel-budgets-api-openapi.yml
  format: yaml
  label: Weel Budgets API
  slug: weel-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-budgets-api-openapi.yml
- filename: weel-categories-api-openapi.yml
  format: yaml
  label: Weel Categories API
  slug: weel-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-categories-api-openapi.yml
- filename: weel-custom-field-budgets-api-openapi.yml
  format: yaml
  label: Weel Custom Field Budgets API
  slug: weel-custom-field-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-custom-field-budgets-api-openapi.yml
- filename: weel-custom-field-options-api-openapi.yml
  format: yaml
  label: Weel Custom Field Options API
  slug: weel-custom-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-custom-field-options-api-openapi.yml
- filename: weel-custom-fields-api-openapi.yml
  format: yaml
  label: Weel Custom Fields API
  slug: weel-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-custom-fields-api-openapi.yml
- filename: weel-invites-api-openapi.yml
  format: yaml
  label: Weel Invites API
  slug: weel-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-invites-api-openapi.yml
- filename: weel-roles-api-openapi.yml
  format: yaml
  label: Weel Roles API
  slug: weel-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-roles-api-openapi.yml
- filename: weel-statements-api-openapi.yml
  format: yaml
  label: Weel Statements API
  slug: weel-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-statements-api-openapi.yml
- filename: weel-tax-rates-api-openapi.yml
  format: yaml
  label: Weel Tax Rates API
  slug: weel-tax-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-tax-rates-api-openapi.yml
- filename: weel-transactions-api-openapi.yml
  format: yaml
  label: Weel Transactions API
  slug: weel-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-transactions-api-openapi.yml
- filename: weel-users-api-openapi.yml
  format: yaml
  label: Weel Users API
  slug: weel-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weel/openapi/weel-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: letsweel.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
  - twilio
hosts:
- cert_expires: Feb  9 02:25:36 2027 GMT
  host: letsweel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 13:29:20 2027 GMT
  host: developer.letsweel.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  3 23:59:59 2027 GMT
  host: public.letsweel.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Weel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Weel
provider_slug: weel
slug: weel-domain-security
source_filename: weel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: letsweel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:25:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.letsweel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 13:29:20 2027 GMT\n  hsts: false\n- host: public.letsweel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: letsweel.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - microsoft\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weel/security/weel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Australia
- Spend Management
- Expense Management
- Corporate Cards
- Accounts Payable
- Card Issuing
- Reimbursement
- Budgets
- Fintech
---

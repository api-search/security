---
api_specs:
- filename: sivo-accounts-api-openapi.yml
  format: yaml
  label: Sivo Accounts API
  slug: sivo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-accounts-api-openapi.yml
- filename: sivo-api-authentication-api-openapi.yml
  format: yaml
  label: Sivo API authentication API
  slug: sivo-api-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-api-authentication-api-openapi.yml
- filename: sivo-balances-api-openapi.yml
  format: yaml
  label: Sivo Balances API
  slug: sivo-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-balances-api-openapi.yml
- filename: sivo-beneficiaries-api-openapi.yml
  format: yaml
  label: Sivo Beneficiaries API
  slug: sivo-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-beneficiaries-api-openapi.yml
- filename: sivo-borrowers-api-openapi.yml
  format: yaml
  label: Sivo Borrowers API
  slug: sivo-borrowers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-borrowers-api-openapi.yml
- filename: sivo-capital-api-openapi.yml
  format: yaml
  label: Sivo Capital API
  slug: sivo-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-capital-api-openapi.yml
- filename: sivo-core-resources-api-openapi.yml
  format: yaml
  label: Sivo Core resources API
  slug: sivo-core-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-core-resources-api-openapi.yml
- filename: sivo-debt-line-management-api-openapi.yml
  format: yaml
  label: Sivo Debt Line Management API
  slug: sivo-debt-line-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-line-management-api-openapi.yml
- filename: sivo-debt-lines-api-openapi.yml
  format: yaml
  label: Sivo Debt Lines API
  slug: sivo-debt-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-lines-api-openapi.yml
- filename: sivo-loans-and-cards-api-openapi.yml
  format: yaml
  label: Sivo Loans and Cards API
  slug: sivo-loans-and-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-loans-and-cards-api-openapi.yml
- filename: sivo-oauth2-api-openapi.yml
  format: yaml
  label: Sivo Oauth2 API
  slug: sivo-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-oauth2-api-openapi.yml
- filename: sivo-payment-api-openapi.yml
  format: yaml
  label: Sivo Payment API
  slug: sivo-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payment-api-openapi.yml
- filename: sivo-payments-and-disbursements-api-openapi.yml
  format: yaml
  label: Sivo Payments and Disbursements API
  slug: sivo-payments-and-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-and-disbursements-api-openapi.yml
- filename: sivo-payments-api-openapi.yml
  format: yaml
  label: Sivo Payments API
  slug: sivo-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-api-openapi.yml
- filename: sivo-receivables-api-openapi.yml
  format: yaml
  label: Sivo Receivables API
  slug: sivo-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-receivables-api-openapi.yml
- filename: sivo-snbx-api-openapi.yml
  format: yaml
  label: Sivo Snbx API
  slug: sivo-snbx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-snbx-api-openapi.yml
- filename: sivo-transactions-api-openapi.yml
  format: yaml
  label: Sivo Transactions API
  slug: sivo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-transactions-api-openapi.yml
- filename: sivo-yield-management-api-openapi.yml
  format: yaml
  label: Sivo Yield Management API
  slug: sivo-yield-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-yield-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sivo.com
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
- cert_expires: Feb  4 19:21:32 2027 GMT
  host: sivo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sivo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sivo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sivo
provider_slug: sivo
slug: sivo-domain-security
source_filename: sivo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sivo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 19:21:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sivo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sivo/security/sivo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Embedded Finance
- Lending
- Debt Capital
- Payouts
- Debt as a Service
- Receivables
---

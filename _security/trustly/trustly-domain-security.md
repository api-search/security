---
api_specs:
- filename: trustly-accounts-api-openapi.yml
  format: yaml
  label: Trustly Group Accounts API
  slug: trustly-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-accounts-api-openapi.yml
- filename: trustly-api-api-openapi.yml
  format: yaml
  label: Trustly Group API
  slug: trustly-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-api-api-openapi.yml
- filename: trustly-countries-api-openapi.yml
  format: yaml
  label: Trustly Group Countries API
  slug: trustly-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-countries-api-openapi.yml
- filename: trustly-customers-api-openapi.yml
  format: yaml
  label: Trustly Group Customers API
  slug: trustly-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-customers-api-openapi.yml
- filename: trustly-identity-api-openapi.yml
  format: yaml
  label: Trustly Group Identity API
  slug: trustly-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-identity-api-openapi.yml
- filename: trustly-networkcheckapi-api-openapi.yml
  format: yaml
  label: Trustly Group Network Check API
  slug: trustly-networkcheckapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-networkcheckapi-api-openapi.yml
- filename: trustly-payments-api-openapi.yml
  format: yaml
  label: Trustly Group Payments API
  slug: trustly-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-payments-api-openapi.yml
- filename: trustly-transactions-api-openapi.yml
  format: yaml
  label: Trustly Group Transactions API
  slug: trustly-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-transactions-api-openapi.yml
- filename: trustly-verifycustomer-api-openapi.yml
  format: yaml
  label: Trustly Group Verify Customer API
  slug: trustly-verifycustomer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-verifycustomer-api-openapi.yml
- filename: trustly-account-data-api-openapi.yml
  format: yaml
  label: Trustly Group Account Data API
  slug: trustly-account-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-account-data-api-openapi.yml
- filename: trustly-dispute-management-api-openapi.yml
  format: yaml
  label: Trustly Group Dispute Management API
  slug: trustly-dispute-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-dispute-management-api-openapi.yml
- filename: trustly-payment-providers-api-openapi.yml
  format: yaml
  label: Trustly Group Payment Providers API
  slug: trustly-payment-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustly/openapi/trustly-payment-providers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trustly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: www.trustly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 00:36:50 2027 GMT
  host: docs.trustly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 16 23:59:59 2027 GMT
  host: api.trustly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trustly Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trustly Group, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Trustly Group
provider_slug: trustly
slug: trustly-domain-security
source_filename: trustly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trustly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.trustly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 26 00:36:50 2027 GMT\n  hsts: null\n- host: api.trustly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trustly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustly/security/trustly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Pay by Bank
- Open Banking
- Account-to-Account
- Payouts
- Direct Debit
- Bank Account Verification
- Identity Verification
- Fintech
- Webhook
- MCP
---

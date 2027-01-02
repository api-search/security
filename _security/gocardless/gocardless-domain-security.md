---
api_specs:
- filename: gocardless-billing-request-flows-api-openapi.yml
  format: yaml
  label: GoCardless Billing Request Flows API
  slug: gocardless-billing-request-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-billing-request-flows-api-openapi.yml
- filename: gocardless-billing-requests-api-openapi.yml
  format: yaml
  label: GoCardless Billing Requests API
  slug: gocardless-billing-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-billing-requests-api-openapi.yml
- filename: gocardless-blocks-api-openapi.yml
  format: yaml
  label: GoCardless Blocks API
  slug: gocardless-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-blocks-api-openapi.yml
- filename: gocardless-creditor-bank-accounts-api-openapi.yml
  format: yaml
  label: GoCardless Creditor Bank Accounts API
  slug: gocardless-creditor-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-creditor-bank-accounts-api-openapi.yml
- filename: gocardless-creditors-api-openapi.yml
  format: yaml
  label: GoCardless Creditors API
  slug: gocardless-creditors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-creditors-api-openapi.yml
- filename: gocardless-customer-bank-accounts-api-openapi.yml
  format: yaml
  label: GoCardless Customer Bank Accounts API
  slug: gocardless-customer-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-customer-bank-accounts-api-openapi.yml
- filename: gocardless-customers-api-openapi.yml
  format: yaml
  label: GoCardless Customers API
  slug: gocardless-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-customers-api-openapi.yml
- filename: gocardless-events-api-openapi.yml
  format: yaml
  label: GoCardless Events API
  slug: gocardless-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-events-api-openapi.yml
- filename: gocardless-instalment-schedules-api-openapi.yml
  format: yaml
  label: GoCardless Instalment Schedules API
  slug: gocardless-instalment-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-instalment-schedules-api-openapi.yml
- filename: gocardless-institutions-api-openapi.yml
  format: yaml
  label: GoCardless Institutions API
  slug: gocardless-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-institutions-api-openapi.yml
- filename: gocardless-mandates-api-openapi.yml
  format: yaml
  label: GoCardless Mandates API
  slug: gocardless-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-mandates-api-openapi.yml
- filename: gocardless-payer-authorisations-api-openapi.yml
  format: yaml
  label: GoCardless Payer Authorisations API
  slug: gocardless-payer-authorisations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-payer-authorisations-api-openapi.yml
- filename: gocardless-payments-api-openapi.yml
  format: yaml
  label: GoCardless Payments API
  slug: gocardless-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-payments-api-openapi.yml
- filename: gocardless-payouts-api-openapi.yml
  format: yaml
  label: GoCardless Payouts API
  slug: gocardless-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-payouts-api-openapi.yml
- filename: gocardless-refunds-api-openapi.yml
  format: yaml
  label: GoCardless Refunds API
  slug: gocardless-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-refunds-api-openapi.yml
- filename: gocardless-subscriptions-api-openapi.yml
  format: yaml
  label: GoCardless Subscriptions API
  slug: gocardless-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardless/openapi/gocardless-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild ";"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gocardless.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - postman
  - twilio
hosts:
- cert_expires: Feb 20 18:38:59 2027 GMT
  host: gocardless.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 12:05:57 2027 GMT
  host: developer.gocardless.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 05:05:52 2027 GMT
  host: api.gocardless.com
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
name: GoCardless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoCardless, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GoCardless
provider_slug: gocardless
slug: gocardless-domain-security
source_filename: gocardless-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gocardless.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:38:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: developer.gocardless.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:05:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gocardless.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:05:52 2027 GMT\n  hsts: null\ndomains:\n- domain: gocardless.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \";\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - postman\n  - twilio\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gocardless/security/gocardless-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Direct Debit
- Bank Debit
- Recurring Payments
- Subscription
- SEPA
- Bacs
- ACH
- Open Banking
- Fintech
---

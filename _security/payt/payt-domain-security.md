---
api_specs:
- filename: payt-administrations-api-openapi.yml
  format: yaml
  label: Payt Administrations API
  slug: payt-administrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-administrations-api-openapi.yml
- filename: payt-companies-api-openapi.yml
  format: yaml
  label: Payt Companies API
  slug: payt-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-companies-api-openapi.yml
- filename: payt-contacts-api-openapi.yml
  format: yaml
  label: Payt Contacts API
  slug: payt-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-contacts-api-openapi.yml
- filename: payt-credit-cases-api-openapi.yml
  format: yaml
  label: Payt Credit Cases API
  slug: payt-credit-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-credit-cases-api-openapi.yml
- filename: payt-debtors-api-openapi.yml
  format: yaml
  label: Payt Debtors API
  slug: payt-debtors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-debtors-api-openapi.yml
- filename: payt-files-api-openapi.yml
  format: yaml
  label: Payt Files API
  slug: payt-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-files-api-openapi.yml
- filename: payt-invoices-api-openapi.yml
  format: yaml
  label: Payt Invoices API
  slug: payt-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-invoices-api-openapi.yml
- filename: payt-messages-api-openapi.yml
  format: yaml
  label: Payt Messages API
  slug: payt-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-messages-api-openapi.yml
- filename: payt-notes-api-openapi.yml
  format: yaml
  label: Payt Notes API
  slug: payt-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-notes-api-openapi.yml
- filename: payt-notifications-api-openapi.yml
  format: yaml
  label: Payt Notifications API
  slug: payt-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-notifications-api-openapi.yml
- filename: payt-order-lines-api-openapi.yml
  format: yaml
  label: Payt Order Lines API
  slug: payt-order-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-order-lines-api-openapi.yml
- filename: payt-orders-api-openapi.yml
  format: yaml
  label: Payt Orders API
  slug: payt-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-orders-api-openapi.yml
- filename: payt-payment-conditions-api-openapi.yml
  format: yaml
  label: Payt Payment Conditions API
  slug: payt-payment-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-payment-conditions-api-openapi.yml
- filename: payt-payment-plans-api-openapi.yml
  format: yaml
  label: Payt Payment Plans API
  slug: payt-payment-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-payment-plans-api-openapi.yml
- filename: payt-payments-api-openapi.yml
  format: yaml
  label: Payt Payments API
  slug: payt-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-payments-api-openapi.yml
- filename: payt-psp-mandates-api-openapi.yml
  format: yaml
  label: Payt Psp Mandates API
  slug: payt-psp-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-psp-mandates-api-openapi.yml
- filename: payt-psp-transactions-api-openapi.yml
  format: yaml
  label: Payt Psp Transactions API
  slug: payt-psp-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-psp-transactions-api-openapi.yml
- filename: payt-tasks-api-openapi.yml
  format: yaml
  label: Payt Tasks API
  slug: payt-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-tasks-api-openapi.yml
- filename: payt-vat-rates-api-openapi.yml
  format: yaml
  label: Payt Vat Rates API
  slug: payt-vat-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-vat-rates-api-openapi.yml
- filename: payt-signup-api-openapi.yml
  format: yaml
  label: Payt Signup API
  slug: payt-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payt/openapi/payt-signup-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:devops@paytsoftware.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: paytsoftware.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 16 13:02:27 2027 GMT
  host: www.paytsoftware.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 10:17:03 2027 GMT
  host: docs.paytsoftware.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: May  6 23:59:59 2027 GMT
  host: api.paytsoftware.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Payt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Payt
provider_slug: payt
slug: payt-domain-security
source_filename: payt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paytsoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 13:02:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.paytsoftware.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:17:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.paytsoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paytsoftware.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:devops@paytsoftware.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payt/security/payt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Applicative Saas
- Accounts Receivable
- Order-to-Cash
- Invoicing
- Debt Collection
- Payments
- Fintech
- Credit Management
- Netherlands
---

---
api_specs:
- filename: subscriptionflow-app-entitlements-api-openapi.yml
  format: yaml
  label: SubscriptionFlow App Entitlements API
  slug: subscriptionflow-app-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-app-entitlements-api-openapi.yml
- filename: subscriptionflow-app-purchases-api-openapi.yml
  format: yaml
  label: SubscriptionFlow App Purchases API
  slug: subscriptionflow-app-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-app-purchases-api-openapi.yml
- filename: subscriptionflow-contacts-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Contacts API
  slug: subscriptionflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-contacts-api-openapi.yml
- filename: subscriptionflow-creditnotes-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Credit Notes API
  slug: subscriptionflow-creditnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-creditnotes-api-openapi.yml
- filename: subscriptionflow-customers-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Customers API
  slug: subscriptionflow-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-customers-api-openapi.yml
- filename: subscriptionflow-entitlements-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Entitlements API
  slug: subscriptionflow-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-entitlements-api-openapi.yml
- filename: subscriptionflow-invoices-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Invoices API
  slug: subscriptionflow-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-invoices-api-openapi.yml
- filename: subscriptionflow-planprice-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Plan Price API
  slug: subscriptionflow-planprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-planprice-api-openapi.yml
- filename: subscriptionflow-plans-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Plans API
  slug: subscriptionflow-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-plans-api-openapi.yml
- filename: subscriptionflow-products-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Products API
  slug: subscriptionflow-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-products-api-openapi.yml
- filename: subscriptionflow-subscriptions-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Subscriptions API
  slug: subscriptionflow-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-subscriptions-api-openapi.yml
- filename: subscriptionflow-token-management-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Token Management API
  slug: subscriptionflow-token-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-token-management-api-openapi.yml
- filename: subscriptionflow-transactions-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Transactions API
  slug: subscriptionflow-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-transactions-api-openapi.yml
- filename: subscriptionflow-usages-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Usages API
  slug: subscriptionflow-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-usages-api-openapi.yml
- filename: subscriptionflow-users-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Users API
  slug: subscriptionflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-users-api-openapi.yml
- filename: subscriptionflow-payment-method-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Payment Method API
  slug: subscriptionflow-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-payment-method-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: subscriptionflow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Mar  3 02:20:06 2027 GMT
  host: www.subscriptionflow.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SubscriptionFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SubscriptionFlow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SubscriptionFlow
provider_slug: subscriptionflow
slug: subscriptionflow-domain-security
source_filename: subscriptionflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.subscriptionflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:20:06 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: subscriptionflow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subscriptionflow/security/subscriptionflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Subscription Management
- Recurring Billing
- Usage-Based Billing
- Invoicing
- Payments
- Entitlements
- Software-as-a-Service
---

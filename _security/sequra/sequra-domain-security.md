---
api_specs:
- filename: sequra-api-accounts-api-openapi.yml
  format: yaml
  label: seQura API Accounts API
  slug: sequra-api-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-api-accounts-api-openapi.yml
- filename: sequra-colonies-api-openapi.yml
  format: yaml
  label: seQura Colonies API
  slug: sequra-colonies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-colonies-api-openapi.yml
- filename: sequra-deliveryreports-api-openapi.yml
  format: yaml
  label: seQura Delivery Reports API
  slug: sequra-deliveryreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-deliveryreports-api-openapi.yml
- filename: sequra-disbursement-api-openapi.yml
  format: yaml
  label: seQura Disbursement API
  slug: sequra-disbursement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-disbursement-api-openapi.yml
- filename: sequra-merchant-stores-api-openapi.yml
  format: yaml
  label: seQura Merchant Stores API
  slug: sequra-merchant-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-merchant-stores-api-openapi.yml
- filename: sequra-merchant-users-api-openapi.yml
  format: yaml
  label: seQura Merchant Users API
  slug: sequra-merchant-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-merchant-users-api-openapi.yml
- filename: sequra-order-update-api-openapi.yml
  format: yaml
  label: seQura Order Update API
  slug: sequra-order-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-order-update-api-openapi.yml
- filename: sequra-orders-api-openapi.yml
  format: yaml
  label: seQura Orders API
  slug: sequra-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-orders-api-openapi.yml
- filename: sequra-payment-methods-api-openapi.yml
  format: yaml
  label: seQura Payment Methods API
  slug: sequra-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-payment-methods-api-openapi.yml
- filename: sequra-payment-receipts-api-openapi.yml
  format: yaml
  label: seQura Payment Receipts API
  slug: sequra-payment-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-payment-receipts-api-openapi.yml
- filename: sequra-pre-approvals-api-openapi.yml
  format: yaml
  label: seQura Pre Approvals API
  slug: sequra-pre-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-pre-approvals-api-openapi.yml
- filename: sequra-product-catalogue-api-openapi.yml
  format: yaml
  label: seQura Product Catalogue API
  slug: sequra-product-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-product-catalogue-api-openapi.yml
- filename: sequra-service-catalogue-api-openapi.yml
  format: yaml
  label: seQura Service Catalogue API
  slug: sequra-service-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-service-catalogue-api-openapi.yml
- filename: sequra-store-integrations-api-openapi.yml
  format: yaml
  label: seQura Store Integrations API
  slug: sequra-store-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-store-integrations-api-openapi.yml
- filename: sequra-subscriptions-api-openapi.yml
  format: yaml
  label: seQura Subscriptions API
  slug: sequra-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sequra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 15 18:49:16 2027 GMT
  host: sequra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 11:47:52 2027 GMT
  host: www.sequra.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: seQura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for seQura, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: seQura
provider_slug: sequra
slug: sequra-domain-security
source_filename: sequra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sequra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 18:49:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.sequra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:47:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sequra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sequra/security/sequra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Buy Now Pay Later
- Installments
- E-Commerce
- Fintech
- Checkout
---

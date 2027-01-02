---
api_specs:
- filename: magento-webhooks-asyncapi.yml
  format: yaml
  label: Adobe Commerce Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/magento/asyncapi/magento-webhooks-asyncapi.yml
- filename: magento-events-asyncapi.yml
  format: yaml
  label: Adobe Commerce Eventing
  slug: events
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/magento/asyncapi/magento-events-asyncapi.yml
- filename: magento-authentication-api-openapi.yml
  format: yaml
  label: magento Authentication API
  slug: magento-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-authentication-api-openapi.yml
- filename: magento-carts-api-openapi.yml
  format: yaml
  label: magento Carts API
  slug: magento-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-carts-api-openapi.yml
- filename: magento-categories-api-openapi.yml
  format: yaml
  label: magento Categories API
  slug: magento-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-categories-api-openapi.yml
- filename: magento-customers-api-openapi.yml
  format: yaml
  label: magento Customers API
  slug: magento-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-customers-api-openapi.yml
- filename: magento-inventory-api-openapi.yml
  format: yaml
  label: magento Inventory API
  slug: magento-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-inventory-api-openapi.yml
- filename: magento-invoices-api-openapi.yml
  format: yaml
  label: magento Invoices API
  slug: magento-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-invoices-api-openapi.yml
- filename: magento-orders-api-openapi.yml
  format: yaml
  label: magento Orders API
  slug: magento-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-orders-api-openapi.yml
- filename: magento-products-api-openapi.yml
  format: yaml
  label: magento Products API
  slug: magento-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-products-api-openapi.yml
- filename: magento-shipments-api-openapi.yml
  format: yaml
  label: magento Shipments API
  slug: magento-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-shipments-api-openapi.yml
- filename: magento-stores-api-openapi.yml
  format: yaml
  label: magento Stores API
  slug: magento-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-stores-api-openapi.yml
- filename: magento-tax-api-openapi.yml
  format: yaml
  label: magento Tax API
  slug: magento-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magento/openapi/magento-tax-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adobe.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - facebook
  - github
  - google
  - miro
  - openai
  - postman
  - stripe
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: business.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: developer.adobe.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Magento Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magento, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Magento
provider_slug: magento
slug: magento-domain-security
source_filename: magento-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: business.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: developer.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: adobe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magento/security/magento-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Catalog
- Headless Commerce
- Magento
---

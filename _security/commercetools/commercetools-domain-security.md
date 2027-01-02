---
api_specs:
- filename: commercetools-carts-api-openapi.yml
  format: yaml
  label: commercetools Carts API
  slug: commercetools-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-carts-api-openapi.yml
- filename: commercetools-categories-api-openapi.yml
  format: yaml
  label: commercetools Categories API
  slug: commercetools-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-categories-api-openapi.yml
- filename: commercetools-customers-api-openapi.yml
  format: yaml
  label: commercetools Customers API
  slug: commercetools-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-customers-api-openapi.yml
- filename: commercetools-importcontainers-api-openapi.yml
  format: yaml
  label: commercetools ImportContainers API
  slug: commercetools-importcontainers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-importcontainers-api-openapi.yml
- filename: commercetools-importoperations-api-openapi.yml
  format: yaml
  label: commercetools ImportOperations API
  slug: commercetools-importoperations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-importoperations-api-openapi.yml
- filename: commercetools-inventory-api-openapi.yml
  format: yaml
  label: commercetools Inventory API
  slug: commercetools-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-inventory-api-openapi.yml
- filename: commercetools-orders-api-openapi.yml
  format: yaml
  label: commercetools Orders API
  slug: commercetools-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-orders-api-openapi.yml
- filename: commercetools-payments-api-openapi.yml
  format: yaml
  label: commercetools Payments API
  slug: commercetools-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-payments-api-openapi.yml
- filename: commercetools-products-api-openapi.yml
  format: yaml
  label: commercetools Products API
  slug: commercetools-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-products-api-openapi.yml
- filename: commercetools-project-api-openapi.yml
  format: yaml
  label: commercetools Project API
  slug: commercetools-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-project-api-openapi.yml
- filename: commercetools-standaloneprices-api-openapi.yml
  format: yaml
  label: commercetools StandalonePrices API
  slug: commercetools-standaloneprices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-standaloneprices-api-openapi.yml
- filename: commercetools-subscriptions-api-openapi.yml
  format: yaml
  label: commercetools Subscriptions API
  slug: commercetools-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-subscriptions-api-openapi.yml
- filename: commercetools-change-history-api-openapi.yml
  format: yaml
  label: commercetools Change History API
  slug: commercetools-change-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-change-history-api-openapi.yml
- filename: commercetools-product-variants-api-openapi.yml
  format: yaml
  label: commercetools Product Variants API
  slug: commercetools-product-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercetools/openapi/commercetools-product-variants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "rapidssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: commercetools.com
  mta_sts: false
  mx: 5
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
  - miro
  - twilio
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: commercetools.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 01:27:04 2027 GMT
  host: docs.commercetools.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: commercetools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for commercetools, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: commercetools
provider_slug: commercetools
slug: commercetools-domain-security
source_filename: commercetools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commercetools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.commercetools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 01:27:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: commercetools.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"rapidssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commercetools/security/commercetools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- Composable Commerce
- E-Commerce
- GraphQL
- REST
- SDK
- Agentic Commerce
---

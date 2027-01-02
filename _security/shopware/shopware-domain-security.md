---
api_specs:
- filename: shopware-account-api-openapi.yml
  format: yaml
  label: Shopware Account API
  slug: shopware-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-account-api-openapi.yml
- filename: shopware-bulk-api-openapi.yml
  format: yaml
  label: Shopware Bulk API
  slug: shopware-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-bulk-api-openapi.yml
- filename: shopware-cart-api-openapi.yml
  format: yaml
  label: Shopware Cart API
  slug: shopware-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-cart-api-openapi.yml
- filename: shopware-category-api-openapi.yml
  format: yaml
  label: Shopware Category API
  slug: shopware-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-category-api-openapi.yml
- filename: shopware-checkout-api-openapi.yml
  format: yaml
  label: Shopware Checkout API
  slug: shopware-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-checkout-api-openapi.yml
- filename: shopware-customer-api-openapi.yml
  format: yaml
  label: Shopware Customer API
  slug: shopware-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-customer-api-openapi.yml
- filename: shopware-navigation-api-openapi.yml
  format: yaml
  label: Shopware Navigation API
  slug: shopware-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-navigation-api-openapi.yml
- filename: shopware-order-api-openapi.yml
  format: yaml
  label: Shopware Order API
  slug: shopware-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-order-api-openapi.yml
- filename: shopware-product-api-openapi.yml
  format: yaml
  label: Shopware Product API
  slug: shopware-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-product-api-openapi.yml
- filename: shopware-search-api-openapi.yml
  format: yaml
  label: Shopware Search API
  slug: shopware-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-search-api-openapi.yml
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
  domain: shopware.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stoplight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: May 16 23:59:59 2027 GMT
  host: www.shopware.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: shopware.stoplight.io
  hsts: null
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
name: Shopware Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shopware, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shopware
provider_slug: shopware
slug: shopware-domain-security
source_filename: shopware-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shopware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: shopware.stoplight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: null\ndomains:\n- domain: shopware.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stoplight.io\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopware/security/shopware-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Open Source
- Headless Commerce
- B2B
- Consumer
- REST
- OAuth
- Authentication
---

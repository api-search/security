---
api_specs:
- filename: bootic-catalog-api-openapi.yml
  format: yaml
  label: Bootic Catalog API
  slug: bootic-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-catalog-api-openapi.yml
- filename: bootic-collections-api-openapi.yml
  format: yaml
  label: Bootic Collections API
  slug: bootic-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-collections-api-openapi.yml
- filename: bootic-content-api-openapi.yml
  format: yaml
  label: Bootic Content API
  slug: bootic-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-content-api-openapi.yml
- filename: bootic-customers-api-openapi.yml
  format: yaml
  label: Bootic Customers API
  slug: bootic-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-customers-api-openapi.yml
- filename: bootic-orders-api-openapi.yml
  format: yaml
  label: Bootic Orders API
  slug: bootic-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-orders-api-openapi.yml
- filename: bootic-price-lists-api-openapi.yml
  format: yaml
  label: Bootic Price Lists API
  slug: bootic-price-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-price-lists-api-openapi.yml
- filename: bootic-product-types-api-openapi.yml
  format: yaml
  label: Bootic Product Types API
  slug: bootic-product-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-product-types-api-openapi.yml
- filename: bootic-products-api-openapi.yml
  format: yaml
  label: Bootic Products API
  slug: bootic-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-products-api-openapi.yml
- filename: bootic-promotions-api-openapi.yml
  format: yaml
  label: Bootic Promotions API
  slug: bootic-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-promotions-api-openapi.yml
- filename: bootic-root-api-openapi.yml
  format: yaml
  label: Bootic Root API
  slug: bootic-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-root-api-openapi.yml
- filename: bootic-sellers-api-openapi.yml
  format: yaml
  label: Bootic Sellers API
  slug: bootic-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-sellers-api-openapi.yml
- filename: bootic-shops-api-openapi.yml
  format: yaml
  label: Bootic Shops API
  slug: bootic-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-shops-api-openapi.yml
- filename: bootic-store-api-openapi.yml
  format: yaml
  label: Bootic Store API
  slug: bootic-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-store-api-openapi.yml
- filename: bootic-subscriptions-api-openapi.yml
  format: yaml
  label: Bootic Subscriptions API
  slug: bootic-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-subscriptions-api-openapi.yml
- filename: bootic-themes-api-openapi.yml
  format: yaml
  label: Bootic Themes API
  slug: bootic-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-themes-api-openapi.yml
- filename: bootic-variants-api-openapi.yml
  format: yaml
  label: Bootic Variants API
  slug: bootic-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-variants-api-openapi.yml
- filename: bootic-volume-discounts-api-openapi.yml
  format: yaml
  label: Bootic Volume Discounts API
  slug: bootic-volume-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-volume-discounts-api-openapi.yml
- filename: bootic-wallets-api-openapi.yml
  format: yaml
  label: Bootic Wallets API
  slug: bootic-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-wallets-api-openapi.yml
- filename: bootic-webhooks-api-openapi.yml
  format: yaml
  label: Bootic Webhooks API
  slug: bootic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bootic/openapi/bootic-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bootic.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onbolder.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 19:22:11 2027 GMT
  host: www.bootic.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 19:53:57 2027 GMT
  host: api.onbolder.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bootic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bootic, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Bootic
provider_slug: bootic
slug: bootic-domain-security
source_filename: bootic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bootic.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:22:11 2027 GMT\n  hsts: null\n- host: api.onbolder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  9 19:53:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bootic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onbolder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bootic/security/bootic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Marketplace
- Chile
- Platform
- Retail
---

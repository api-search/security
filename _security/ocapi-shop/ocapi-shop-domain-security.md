---
api_specs:
- filename: ocapi-shop-account-api-openapi.yml
  format: yaml
  label: ocapi-shop Account API
  slug: ocapi-shop-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-account-api-openapi.yml
- filename: ocapi-shop-categories-api-openapi.yml
  format: yaml
  label: ocapi-shop Categories API
  slug: ocapi-shop-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-categories-api-openapi.yml
- filename: ocapi-shop-discounts-api-openapi.yml
  format: yaml
  label: ocapi-shop Discounts API
  slug: ocapi-shop-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-discounts-api-openapi.yml
- filename: ocapi-shop-domains-api-openapi.yml
  format: yaml
  label: ocapi-shop Domains API
  slug: ocapi-shop-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-domains-api-openapi.yml
- filename: ocapi-shop-drivers-api-openapi.yml
  format: yaml
  label: ocapi-shop Drivers API
  slug: ocapi-shop-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-drivers-api-openapi.yml
- filename: ocapi-shop-images-api-openapi.yml
  format: yaml
  label: ocapi-shop Images API
  slug: ocapi-shop-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-images-api-openapi.yml
- filename: ocapi-shop-insights-api-openapi.yml
  format: yaml
  label: ocapi-shop Insights API
  slug: ocapi-shop-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-insights-api-openapi.yml
- filename: ocapi-shop-orders-api-openapi.yml
  format: yaml
  label: ocapi-shop Orders API
  slug: ocapi-shop-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-orders-api-openapi.yml
- filename: ocapi-shop-partners-api-openapi.yml
  format: yaml
  label: ocapi-shop Partners API
  slug: ocapi-shop-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-partners-api-openapi.yml
- filename: ocapi-shop-products-api-openapi.yml
  format: yaml
  label: ocapi-shop Products API
  slug: ocapi-shop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-products-api-openapi.yml
- filename: ocapi-shop-settings-api-openapi.yml
  format: yaml
  label: ocapi-shop Settings API
  slug: ocapi-shop-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-settings-api-openapi.yml
- filename: ocapi-shop-storefront-api-openapi.yml
  format: yaml
  label: ocapi-shop Storefront API
  slug: ocapi-shop-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-storefront-api-openapi.yml
- filename: ocapi-shop-stores-api-openapi.yml
  format: yaml
  label: ocapi-shop Stores API
  slug: ocapi-shop-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-stores-api-openapi.yml
- filename: ocapi-shop-tables-api-openapi.yml
  format: yaml
  label: ocapi-shop Tables API
  slug: ocapi-shop-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-tables-api-openapi.yml
- filename: ocapi-shop-team-api-openapi.yml
  format: yaml
  label: ocapi-shop Team API
  slug: ocapi-shop-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-team-api-openapi.yml
- filename: ocapi-shop-webhooks-api-openapi.yml
  format: yaml
  label: ocapi-shop Webhooks API
  slug: ocapi-shop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocapi-shop/openapi/ocapi-shop-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ocapi.shop
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 23:12:44 2027 GMT
  host: ocapi.shop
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
- cert_expires: Mar  9 23:12:44 2027 GMT
  host: dashboard.ocapi.shop
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ocapi-shop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ocapi-shop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ocapi-shop
provider_slug: ocapi-shop
slug: ocapi-shop-domain-security
source_filename: ocapi-shop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ocapi.shop\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:12:44 2027 GMT\n  hsts: null\n- host: dashboard.ocapi.shop\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:12:44 2027 GMT\n  hsts: false\ndomains:\n- domain: ocapi.shop\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ocapi-shop/security/ocapi-shop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Catalog
- No‑commission sales
---

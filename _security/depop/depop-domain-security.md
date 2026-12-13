---
api_specs:
- filename: depop-api-status-api-openapi.yml
  format: yaml
  label: depop API status API
  slug: depop-api-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-api-status-api-openapi.yml
- filename: depop-authentication-api-openapi.yml
  format: yaml
  label: depop Authentication API
  slug: depop-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-authentication-api-openapi.yml
- filename: depop-docs-api-openapi.yml
  format: yaml
  label: depop Docs API
  slug: depop-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-docs-api-openapi.yml
- filename: depop-insights-api-openapi.yml
  format: yaml
  label: depop Insights API
  slug: depop-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-insights-api-openapi.yml
- filename: depop-orders-api-openapi.yml
  format: yaml
  label: depop Orders API
  slug: depop-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-orders-api-openapi.yml
- filename: depop-pricing-inspiration-api-openapi.yml
  format: yaml
  label: depop Pricing Inspiration API
  slug: depop-pricing-inspiration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-pricing-inspiration-api-openapi.yml
- filename: depop-products-api-openapi.yml
  format: yaml
  label: depop Products API
  slug: depop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-api-openapi.yml
- filename: depop-products-by-product-id-api-openapi.yml
  format: yaml
  label: depop Products - By Product ID API
  slug: depop-products-by-product-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-by-product-id-api-openapi.yml
- filename: depop-products-by-sku-api-openapi.yml
  format: yaml
  label: depop Products - By SKU API
  slug: depop-products-by-sku-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-by-sku-api-openapi.yml
- filename: depop-products-by-slug-api-openapi.yml
  format: yaml
  label: depop Products - By Slug API
  slug: depop-products-by-slug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-by-slug-api-openapi.yml
- filename: depop-products-legacy-deprecated-api-openapi.yml
  format: yaml
  label: depop Products - Legacy (Deprecated) API
  slug: depop-products-legacy-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-legacy-deprecated-api-openapi.yml
- filename: depop-shop-management-api-openapi.yml
  format: yaml
  label: depop Shop Management API
  slug: depop-shop-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-shop-management-api-openapi.yml
- filename: depop-webhook-configuration-api-openapi.yml
  format: yaml
  label: depop Webhook Configuration API
  slug: depop-webhook-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-webhook-configuration-api-openapi.yml
- filename: depop-seller-api-api-openapi.yml
  format: yaml
  label: depop Seller API
  slug: depop-seller-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-seller-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: depop.com
  spf: true
hosts:
- cert_expires: Jan 30 18:00:25 2027 GMT
  host: www.depop.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 12 12:18:53 2027 GMT
  host: partnerapi.depop.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 10 08:00:51 2027 GMT
  host: partnerapi-staging.depop.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: depop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for depop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: depop
provider_slug: depop
slug: depop-domain-security
source_filename: depop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.depop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:00:25 2027 GMT\n  hsts: null\n- host: partnerapi.depop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 12:18:53 2027 GMT\n  hsts: null\n- host: partnerapi-staging.depop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 08:00:51 2027 GMT\n  hsts: null\ndomains:\n- domain: depop.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/depop/security/depop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fashion
- Marketplace
- E-Commerce
- Resale
- Retail
- Inventory
- Order
- Sustainability
---

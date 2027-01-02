---
api_specs:
- filename: tiendanube-categories-api-openapi.yml
  format: yaml
  label: Tiendanube Categories API
  slug: tiendanube-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-categories-api-openapi.yml
- filename: tiendanube-coupons-api-openapi.yml
  format: yaml
  label: Tiendanube Coupons API
  slug: tiendanube-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-coupons-api-openapi.yml
- filename: tiendanube-customers-api-openapi.yml
  format: yaml
  label: Tiendanube Customers API
  slug: tiendanube-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-customers-api-openapi.yml
- filename: tiendanube-fulfillment-orders-api-openapi.yml
  format: yaml
  label: Tiendanube Fulfillment Orders API
  slug: tiendanube-fulfillment-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-fulfillment-orders-api-openapi.yml
- filename: tiendanube-orders-api-openapi.yml
  format: yaml
  label: Tiendanube Orders API
  slug: tiendanube-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-orders-api-openapi.yml
- filename: tiendanube-payment-providers-api-openapi.yml
  format: yaml
  label: Tiendanube Payment Providers API
  slug: tiendanube-payment-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-payment-providers-api-openapi.yml
- filename: tiendanube-product-images-api-openapi.yml
  format: yaml
  label: Tiendanube Product Images API
  slug: tiendanube-product-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-product-images-api-openapi.yml
- filename: tiendanube-product-variants-api-openapi.yml
  format: yaml
  label: Tiendanube Product Variants API
  slug: tiendanube-product-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-product-variants-api-openapi.yml
- filename: tiendanube-products-api-openapi.yml
  format: yaml
  label: Tiendanube Products API
  slug: tiendanube-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-products-api-openapi.yml
- filename: tiendanube-scripts-api-openapi.yml
  format: yaml
  label: Tiendanube Scripts API
  slug: tiendanube-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-scripts-api-openapi.yml
- filename: tiendanube-shipping-carriers-api-openapi.yml
  format: yaml
  label: Tiendanube Shipping Carriers API
  slug: tiendanube-shipping-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-shipping-carriers-api-openapi.yml
- filename: tiendanube-webhooks-api-openapi.yml
  format: yaml
  label: Tiendanube Webhooks API
  slug: tiendanube-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiendanube/openapi/tiendanube-webhooks-api-openapi.yml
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
  domain: tiendanube.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 10:35:37 2027 GMT
  host: www.tiendanube.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tiendanube Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiendanube, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Tiendanube
provider_slug: tiendanube
slug: tiendanube-domain-security
source_filename: tiendanube-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tiendanube.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:35:37 2027 GMT\n  hsts: false\ndomains:\n- domain: tiendanube.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiendanube/security/tiendanube-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Retail
- Latin America
- Storefront
- Product
- Order
---

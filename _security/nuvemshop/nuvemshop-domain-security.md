---
api_specs:
- filename: nuvemshop-categories-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Categories API
  slug: nuvemshop-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-categories-api-openapi.yml
- filename: nuvemshop-coupons-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Coupons API
  slug: nuvemshop-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-coupons-api-openapi.yml
- filename: nuvemshop-customers-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Customers API
  slug: nuvemshop-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-customers-api-openapi.yml
- filename: nuvemshop-orders-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Orders API
  slug: nuvemshop-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-orders-api-openapi.yml
- filename: nuvemshop-product-images-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Product Images API
  slug: nuvemshop-product-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-product-images-api-openapi.yml
- filename: nuvemshop-product-variants-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Product Variants API
  slug: nuvemshop-product-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-product-variants-api-openapi.yml
- filename: nuvemshop-products-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Products API
  slug: nuvemshop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-products-api-openapi.yml
- filename: nuvemshop-scripts-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Scripts API
  slug: nuvemshop-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-scripts-api-openapi.yml
- filename: nuvemshop-store-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Store API
  slug: nuvemshop-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-store-api-openapi.yml
- filename: nuvemshop-webhooks-api-openapi.yml
  format: yaml
  label: Nuvemshop / Tiendanube Webhooks API
  slug: nuvemshop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvemshop/openapi/nuvemshop-webhooks-api-openapi.yml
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
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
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
name: Nuvemshop / Tiendanube Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nuvemshop / Tiendanube, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nuvemshop / Tiendanube
provider_slug: nuvemshop
slug: nuvemshop-domain-security
source_filename: nuvemshop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tiendanube.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:35:37 2027 GMT\n  hsts: false\ndomains:\n- domain: tiendanube.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nuvemshop/security/nuvemshop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Online Store
- Latin America
- Brazil
- Argentina
- Storefront
- Product
- Order
- Merchants
- Webhook
- Software-as-a-Service
---

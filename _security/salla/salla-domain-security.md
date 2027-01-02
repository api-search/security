---
api_specs:
- filename: salla-webhooks-asyncapi.yml
  format: yaml
  label: Salla Webhooks
  slug: salla-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/salla/openapi/salla-webhooks-asyncapi.yml
- filename: salla-branches-api-openapi.yml
  format: yaml
  label: Salla Branches API
  slug: salla-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-branches-api-openapi.yml
- filename: salla-brands-api-openapi.yml
  format: yaml
  label: Salla Brands API
  slug: salla-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-brands-api-openapi.yml
- filename: salla-carts-api-openapi.yml
  format: yaml
  label: Salla Carts API
  slug: salla-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-carts-api-openapi.yml
- filename: salla-categories-api-openapi.yml
  format: yaml
  label: Salla Categories API
  slug: salla-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-categories-api-openapi.yml
- filename: salla-coupons-api-openapi.yml
  format: yaml
  label: Salla Coupons API
  slug: salla-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-coupons-api-openapi.yml
- filename: salla-customers-api-openapi.yml
  format: yaml
  label: Salla Customers API
  slug: salla-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-customers-api-openapi.yml
- filename: salla-financial-api-openapi.yml
  format: yaml
  label: Salla Financial API
  slug: salla-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-financial-api-openapi.yml
- filename: salla-localization-api-openapi.yml
  format: yaml
  label: Salla Localization API
  slug: salla-localization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-localization-api-openapi.yml
- filename: salla-oauth-api-openapi.yml
  format: yaml
  label: Salla OAuth API
  slug: salla-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-oauth-api-openapi.yml
- filename: salla-orders-api-openapi.yml
  format: yaml
  label: Salla Orders API
  slug: salla-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-orders-api-openapi.yml
- filename: salla-products-api-openapi.yml
  format: yaml
  label: Salla Products API
  slug: salla-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-products-api-openapi.yml
- filename: salla-shipments-api-openapi.yml
  format: yaml
  label: Salla Shipments API
  slug: salla-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-shipments-api-openapi.yml
- filename: salla-store-api-openapi.yml
  format: yaml
  label: Salla Store API
  slug: salla-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-store-api-openapi.yml
- filename: salla-webhooks-api-openapi.yml
  format: yaml
  label: Salla Webhooks API
  slug: salla-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-webhooks-api-openapi.yml
- filename: salla-zones-api-openapi.yml
  format: yaml
  label: Salla Zones API
  slug: salla-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-zones-api-openapi.yml
- filename: salla-shipping-api-openapi.yml
  format: yaml
  label: Salla Shipping API
  slug: salla-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salla/openapi/salla-shipping-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: salla.dev
  spf: true
- caa:
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: salla.com
  spf: true
hosts:
- cert_expires: Feb  9 20:35:36 2027 GMT
  host: salla.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 00:22:05 2027 GMT
  host: salla.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 08:02:54 2027 GMT
  host: docs.salla.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Salla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salla, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Salla
provider_slug: salla
slug: salla-domain-security
source_filename: salla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salla.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:35:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: salla.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:22:05 2027 GMT\n  hsts: null\n- host: docs.salla.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:02:54 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: salla.dev\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: salla.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"globalsign.com\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salla/security/salla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Arabic
- E-Commerce
- GCC
- Headless Commerce
- Merchants
- MENA
- Online Store
- Retail
- Saudi Arabia
- Small Business
- Storefront
---

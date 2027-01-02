---
api_specs:
- filename: marketsdk-buyers-api-openapi.yml
  format: yaml
  label: MarketSDK Buyers API
  slug: marketsdk-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-buyers-api-openapi.yml
- filename: marketsdk-categories-api-openapi.yml
  format: yaml
  label: MarketSDK Categories API
  slug: marketsdk-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-categories-api-openapi.yml
- filename: marketsdk-listings-api-openapi.yml
  format: yaml
  label: MarketSDK Listings API
  slug: marketsdk-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-listings-api-openapi.yml
- filename: marketsdk-marketplace-api-openapi.yml
  format: yaml
  label: MarketSDK Marketplace API
  slug: marketsdk-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-marketplace-api-openapi.yml
- filename: marketsdk-moderation-api-openapi.yml
  format: yaml
  label: MarketSDK Moderation API
  slug: marketsdk-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-moderation-api-openapi.yml
- filename: marketsdk-orders-api-openapi.yml
  format: yaml
  label: MarketSDK Orders API
  slug: marketsdk-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-orders-api-openapi.yml
- filename: marketsdk-payments-api-openapi.yml
  format: yaml
  label: MarketSDK Payments API
  slug: marketsdk-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-payments-api-openapi.yml
- filename: marketsdk-reputation-api-openapi.yml
  format: yaml
  label: MarketSDK Reputation API
  slug: marketsdk-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-reputation-api-openapi.yml
- filename: marketsdk-reviews-api-openapi.yml
  format: yaml
  label: MarketSDK Reviews API
  slug: marketsdk-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-reviews-api-openapi.yml
- filename: marketsdk-search-api-openapi.yml
  format: yaml
  label: MarketSDK Search API
  slug: marketsdk-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-search-api-openapi.yml
- filename: marketsdk-sellers-api-openapi.yml
  format: yaml
  label: MarketSDK Sellers API
  slug: marketsdk-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-sellers-api-openapi.yml
- filename: marketsdk-trust-api-openapi.yml
  format: yaml
  label: MarketSDK Trust API
  slug: marketsdk-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-trust-api-openapi.yml
- filename: marketsdk-webhooks-api-openapi.yml
  format: yaml
  label: MarketSDK Webhooks API
  slug: marketsdk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketsdk/openapi/marketsdk-webhooks-api-openapi.yml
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
  domain: marketsdk.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 02:54:40 2027 GMT
  host: marketsdk.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 00:33:18 2027 GMT
  host: api.marketsdk.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MarketSDK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MarketSDK, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MarketSDK
provider_slug: marketsdk
slug: marketsdk-domain-security
source_filename: marketsdk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marketsdk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:54:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.marketsdk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:33:18 2027 GMT\n  hsts: null\ndomains:\n- domain: marketsdk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marketsdk/security/marketsdk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Software-as-a-Service
- Payments
- Trust
---

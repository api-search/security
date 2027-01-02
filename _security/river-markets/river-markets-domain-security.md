---
api_specs:
- filename: river-markets-balance-api-openapi.yml
  format: yaml
  label: River Markets Balance API
  slug: river-markets-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-balance-api-openapi.yml
- filename: river-markets-complex-orders-api-openapi.yml
  format: yaml
  label: River Markets Complex Orders API
  slug: river-markets-complex-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-complex-orders-api-openapi.yml
- filename: river-markets-fair-values-api-openapi.yml
  format: yaml
  label: River Markets Fair Values API
  slug: river-markets-fair-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-fair-values-api-openapi.yml
- filename: river-markets-fills-api-openapi.yml
  format: yaml
  label: River Markets Fills API
  slug: river-markets-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-fills-api-openapi.yml
- filename: river-markets-generic-assets-api-openapi.yml
  format: yaml
  label: River Markets Generic Assets API
  slug: river-markets-generic-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-generic-assets-api-openapi.yml
- filename: river-markets-markets-api-openapi.yml
  format: yaml
  label: River Markets API
  slug: river-markets-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-markets-api-openapi.yml
- filename: river-markets-orders-api-openapi.yml
  format: yaml
  label: River Markets Orders API
  slug: river-markets-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-orders-api-openapi.yml
- filename: river-markets-positions-api-openapi.yml
  format: yaml
  label: River Markets Positions API
  slug: river-markets-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-positions-api-openapi.yml
- filename: river-markets-prices-api-openapi.yml
  format: yaml
  label: River Markets Prices API
  slug: river-markets-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-prices-api-openapi.yml
- filename: river-markets-subaccounts-api-openapi.yml
  format: yaml
  label: River Markets Subaccounts API
  slug: river-markets-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-subaccounts-api-openapi.yml
- filename: river-markets-tradeprints-api-openapi.yml
  format: yaml
  label: River Markets Tradeprints API
  slug: river-markets-tradeprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-tradeprints-api-openapi.yml
- filename: river-markets-watchlists-api-openapi.yml
  format: yaml
  label: River Markets Watchlists API
  slug: river-markets-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-watchlists-api-openapi.yml
- filename: river-markets-order-books-api-openapi.yml
  format: yaml
  label: River Markets Order Books API
  slug: river-markets-order-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/river-markets/openapi/river-markets-order-books-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: rivermarkets.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: www.rivermarkets.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 13:48:24 2027 GMT
  host: docs.rivermarkets.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: api.rivermarkets.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: River Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for River Markets, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: River Markets
provider_slug: river-markets
slug: river-markets-domain-security
source_filename: river-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rivermarkets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\n- host: docs.rivermarkets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:48:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rivermarkets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rivermarkets.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/river-markets/security/river-markets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Prediction Markets
- Trading
- Prime Brokerage
- Financial Services
- Order Management
- Market Data
- WebSocket
- Fintech
- Real-Time
---

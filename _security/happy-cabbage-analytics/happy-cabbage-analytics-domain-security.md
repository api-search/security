---
api_specs:
- filename: happy-cabbage-analytics-blockout-dates-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Blockout Dates API
  slug: happy-cabbage-analytics-blockout-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-blockout-dates-api-openapi.yml
- filename: happy-cabbage-analytics-daily-sales-metadata-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Daily Sales Metadata API
  slug: happy-cabbage-analytics-daily-sales-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-daily-sales-metadata-api-openapi.yml
- filename: happy-cabbage-analytics-identity-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Identity API
  slug: happy-cabbage-analytics-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-identity-api-openapi.yml
- filename: happy-cabbage-analytics-inventory-health-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Inventory Health API
  slug: happy-cabbage-analytics-inventory-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-inventory-health-api-openapi.yml
- filename: happy-cabbage-analytics-orders-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Orders API
  slug: happy-cabbage-analytics-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-orders-api-openapi.yml
- filename: happy-cabbage-analytics-packages-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Packages API
  slug: happy-cabbage-analytics-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-packages-api-openapi.yml
- filename: happy-cabbage-analytics-pos-brands-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics POS Brands API
  slug: happy-cabbage-analytics-pos-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-pos-brands-api-openapi.yml
- filename: happy-cabbage-analytics-pos-categories-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics POS Categories API
  slug: happy-cabbage-analytics-pos-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-pos-categories-api-openapi.yml
- filename: happy-cabbage-analytics-product-inventory-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Product Inventory API
  slug: happy-cabbage-analytics-product-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-product-inventory-api-openapi.yml
- filename: happy-cabbage-analytics-product-line-inventory-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Product Line Inventory API
  slug: happy-cabbage-analytics-product-line-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-product-line-inventory-api-openapi.yml
- filename: happy-cabbage-analytics-product-lines-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Product Lines API
  slug: happy-cabbage-analytics-product-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-product-lines-api-openapi.yml
- filename: happy-cabbage-analytics-stores-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Stores API
  slug: happy-cabbage-analytics-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-stores-api-openapi.yml
- filename: happy-cabbage-analytics-universal-brands-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Universal Brands API
  slug: happy-cabbage-analytics-universal-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-universal-brands-api-openapi.yml
- filename: happy-cabbage-analytics-universal-categories-api-openapi.yml
  format: yaml
  label: Happy Cabbage Analytics Universal Categories API
  slug: happy-cabbage-analytics-universal-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happy-cabbage-analytics/openapi/happy-cabbage-analytics-universal-categories-api-openapi.yml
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
  domain: happycabbage.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cabbage.pub
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 01:20:42 2027 GMT
  host: www.happycabbage.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 13 00:06:43 2027 GMT
  host: cabbage.pub
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 12:17:53 2027 GMT
  host: api.happycabbage.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Happy Cabbage Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Happy Cabbage Analytics, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Happy Cabbage Analytics
provider_slug: happy-cabbage-analytics
slug: happy-cabbage-analytics-domain-security
source_filename: happy-cabbage-analytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.happycabbage.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:20:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cabbage.pub\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 00:06:43 2027 GMT\n  hsts: null\n- host: api.happycabbage.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:17:53 2027 GMT\n  hsts: null\ndomains:\n- domain: happycabbage.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: cabbage.pub\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/happy-cabbage-analytics/security/happy-cabbage-analytics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cannabis
- Retail
- Inventory
- Analytics
- Purchasing
- Point-of-Sale
- Wholesale
- Demand Forecasting
- Supply Chain
- Agent-Native
---

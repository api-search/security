---
api_specs:
- filename: stockx-batch-api-openapi.yml
  format: yaml
  label: StockX Batch API
  slug: stockx-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockx/openapi/stockx-batch-api-openapi.yml
- filename: stockx-catalog-api-openapi.yml
  format: yaml
  label: StockX Catalog API
  slug: stockx-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockx/openapi/stockx-catalog-api-openapi.yml
- filename: stockx-listings-api-openapi.yml
  format: yaml
  label: StockX Listings API
  slug: stockx-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockx/openapi/stockx-listings-api-openapi.yml
- filename: stockx-order-api-openapi.yml
  format: yaml
  label: StockX Order API
  slug: stockx-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockx/openapi/stockx-order-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stockx.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - miro
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb  7 05:37:25 2027 GMT
  host: stockx.com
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
- cert_expires: Feb  7 05:37:25 2027 GMT
  host: developer.stockx.com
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
- cert_expires: Feb  7 05:37:25 2027 GMT
  host: api.stockx.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: StockX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StockX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StockX
provider_slug: stockx
slug: stockx-domain-security
source_filename: stockx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stockx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:37:25 2027 GMT\n  hsts: null\n- host: developer.stockx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:37:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stockx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:37:25 2027 GMT\n  hsts: null\ndomains:\n- domain: stockx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - miro\n  - openai\n  - postman\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stockx/security/stockx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- E-Commerce
- Sneakers
- Streetwear
- Resale
- Collectibles
- Catalog
- Selling
- Order
- Fashion
---

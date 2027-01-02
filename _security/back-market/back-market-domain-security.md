---
api_specs:
- filename: back-market-backbox-api-openapi.yml
  format: yaml
  label: Back Market Backbox API
  slug: back-market-backbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-backbox-api-openapi.yml
- filename: back-market-backship-api-openapi.yml
  format: yaml
  label: Back Market Backship API
  slug: back-market-backship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-backship-api-openapi.yml
- filename: back-market-care-api-openapi.yml
  format: yaml
  label: Back Market Care API
  slug: back-market-care-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-care-api-openapi.yml
- filename: back-market-categories-api-openapi.yml
  format: yaml
  label: Back Market Categories API
  slug: back-market-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-categories-api-openapi.yml
- filename: back-market-listings-api-openapi.yml
  format: yaml
  label: Back Market Listings API
  slug: back-market-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-listings-api-openapi.yml
- filename: back-market-orderline-api-openapi.yml
  format: yaml
  label: Back Market Orderline API
  slug: back-market-orderline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-orderline-api-openapi.yml
- filename: back-market-orders-api-openapi.yml
  format: yaml
  label: Back Market Orders API
  slug: back-market-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-orders-api-openapi.yml
- filename: back-market-buy-back-api-openapi.yml
  format: yaml
  label: Back Market Buy Back API
  slug: back-market-buy-back-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-buy-back-api-openapi.yml
- filename: back-market-task-manager-api-openapi.yml
  format: yaml
  label: Back Market task manager API
  slug: back-market-task-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/back-market/openapi/back-market-task-manager-api-openapi.yml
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
  domain: backmarket.com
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
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: backmarket.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 13:00:55 2027 GMT
  host: www.backmarket.com
  hsts: true
  hsts_max_age: 15768000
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
- cert_expires: Jan 21 08:11:48 2027 GMT
  host: api.backmarket.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 01:24:00 2027 GMT
  host: preprod.backmarket.co.jp
  hsts: true
  hsts_max_age: 15768000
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
name: Back Market Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Back Market, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Back Market
provider_slug: back-market
slug: back-market-domain-security
source_filename: back-market-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.backmarket.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:00:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.backmarket.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:11:48 2027 GMT\n  hsts: false\n- host: preprod.backmarket.co.jp\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:24:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: backmarket.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: backmarket.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/back-market/security/back-market-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Marketplace
- Retail
- Refurbished Electronics
- Circular Economy
- Order
- Listings
- Product Catalog
- Logistics
- Customer Service
---

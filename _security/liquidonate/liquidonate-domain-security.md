---
api_specs:
- filename: liquidonate-donate-api-openapi.yml
  format: yaml
  label: LiquiDonate Donate API
  slug: liquidonate-donate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidonate/openapi/liquidonate-donate-api-openapi.yml
- filename: liquidonate-match-api-openapi.yml
  format: yaml
  label: LiquiDonate Match API
  slug: liquidonate-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidonate/openapi/liquidonate-match-api-openapi.yml
- filename: liquidonate-orders-api-openapi.yml
  format: yaml
  label: LiquiDonate Orders API
  slug: liquidonate-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidonate/openapi/liquidonate-orders-api-openapi.yml
- filename: liquidonate-retailer-api-openapi.yml
  format: yaml
  label: LiquiDonate Retailer API
  slug: liquidonate-retailer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidonate/openapi/liquidonate-retailer-api-openapi.yml
- filename: liquidonate-ship-api-openapi.yml
  format: yaml
  label: LiquiDonate Ship API
  slug: liquidonate-ship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidonate/openapi/liquidonate-ship-api-openapi.yml
- filename: liquidonate-returnsdirect-by-liquidonate-beta-api-openapi.yml
  format: yaml
  label: LiquiDonate ReturnsDirect By LiquiDonate (Beta) API
  slug: liquidonate-returnsdirect-by-liquidonate-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidonate/openapi/liquidonate-returnsdirect-by-liquidonate-beta-api-openapi.yml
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
  domain: liquidonate.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - postman
  - stripe
hosts:
- cert_expires: Feb 15 21:03:14 2027 GMT
  host: www.liquidonate.com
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
- cert_expires: Feb 23 14:50:50 2027 GMT
  host: docs-magicmatch.liquidonate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 14:50:50 2027 GMT
  host: api.liquidonate.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: LiquiDonate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LiquiDonate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LiquiDonate
provider_slug: liquidonate
slug: liquidonate-domain-security
source_filename: liquidonate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.liquidonate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:03:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs-magicmatch.liquidonate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:50:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.liquidonate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:50:50 2027 GMT\n  hsts: null\ndomains:\n- domain: liquidonate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - apple\n  - google\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liquidonate/security/liquidonate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Reverse Logistics
- Returns Management
- Donations
- Non-Profit
- Retail
- E-Commerce
- Sustainability
- Circular Economy
- Shipping
- Supply Chain
- Excess Inventory
- Company
---

---
api_specs:
- filename: shipbob-subpackage-billing-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Billing API
  slug: shipbob-subpackage-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-billing-api-openapi.yml
- filename: shipbob-subpackage-channels-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Channels API
  slug: shipbob-subpackage-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-channels-api-openapi.yml
- filename: shipbob-subpackage-inventory-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Inventory API
  slug: shipbob-subpackage-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-inventory-api-openapi.yml
- filename: shipbob-subpackage-locations-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Locations API
  slug: shipbob-subpackage-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-locations-api-openapi.yml
- filename: shipbob-subpackage-orders-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Orders API
  slug: shipbob-subpackage-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-orders-api-openapi.yml
- filename: shipbob-subpackage-products-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Products API
  slug: shipbob-subpackage-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-products-api-openapi.yml
- filename: shipbob-subpackage-receiving-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Receiving API
  slug: shipbob-subpackage-receiving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-receiving-api-openapi.yml
- filename: shipbob-subpackage-returns-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Returns API
  slug: shipbob-subpackage-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-returns-api-openapi.yml
- filename: shipbob-subpackage-simulations-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Simulations API
  slug: shipbob-subpackage-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-simulations-api-openapi.yml
- filename: shipbob-subpackage-webhooks-api-openapi.yml
  format: yaml
  label: ShipBob Subpackage Webhooks API
  slug: shipbob-subpackage-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbob/openapi/shipbob-subpackage-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shipbob.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Jan 19 15:18:14 2027 GMT
  host: www.shipbob.com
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
- cert_expires: Feb 23 18:56:21 2027 GMT
  host: developer.shipbob.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 19 15:18:14 2027 GMT
  host: api.shipbob.com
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
name: ShipBob Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShipBob, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ShipBob
provider_slug: shipbob
slug: shipbob-domain-security
source_filename: shipbob-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shipbob.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:18:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.shipbob.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:56:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.shipbob.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:18:14 2027 GMT\n  hsts: null\ndomains:\n- domain: shipbob.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipbob/security/shipbob-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Fulfillment
- 3PL
- E-Commerce
- Inventory
- Warehousing
- Shipping
- Direct to Consumer
---

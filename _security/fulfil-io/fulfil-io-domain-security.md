---
api_specs:
- filename: fulfil-io-authentication-api-openapi.yml
  format: yaml
  label: Fulfil Authentication API
  slug: fulfil-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-authentication-api-openapi.yml
- filename: fulfil-io-customers-api-openapi.yml
  format: yaml
  label: Fulfil Customers API
  slug: fulfil-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-customers-api-openapi.yml
- filename: fulfil-io-inventory-stock-api-openapi.yml
  format: yaml
  label: Fulfil Inventory & Stock API
  slug: fulfil-io-inventory-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-inventory-stock-api-openapi.yml
- filename: fulfil-io-manufacturing-api-openapi.yml
  format: yaml
  label: Fulfil Manufacturing API
  slug: fulfil-io-manufacturing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-manufacturing-api-openapi.yml
- filename: fulfil-io-model-interface-api-openapi.yml
  format: yaml
  label: Fulfil Model Interface API
  slug: fulfil-io-model-interface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-model-interface-api-openapi.yml
- filename: fulfil-io-products-variants-api-openapi.yml
  format: yaml
  label: Fulfil Products & Variants API
  slug: fulfil-io-products-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-products-variants-api-openapi.yml
- filename: fulfil-io-purchases-api-openapi.yml
  format: yaml
  label: Fulfil Purchases API
  slug: fulfil-io-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-purchases-api-openapi.yml
- filename: fulfil-io-sales-orders-api-openapi.yml
  format: yaml
  label: Fulfil Sales Orders API
  slug: fulfil-io-sales-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-sales-orders-api-openapi.yml
- filename: fulfil-io-shipments-api-openapi.yml
  format: yaml
  label: Fulfil Shipments API
  slug: fulfil-io-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-shipments-api-openapi.yml
- filename: fulfil-io-webhooks-api-openapi.yml
  format: yaml
  label: Fulfil Webhooks API
  slug: fulfil-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulfil-io/openapi/fulfil-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fulfil.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  3 04:50:08 2027 GMT
  host: www.fulfil.io
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 04:50:08 2027 GMT
  host: developers.fulfil.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fulfil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fulfil, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Fulfil
provider_slug: fulfil-io
slug: fulfil-io-domain-security
source_filename: fulfil-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fulfil.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:50:08 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: developers.fulfil.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:50:08 2027 GMT\n  hsts: false\ndomains:\n- domain: fulfil.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  -\
  \ slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fulfil-io/security/fulfil-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- ERP
- E-Commerce
- Order Management
- Inventory
- Warehouse Management
- Manufacturing
---

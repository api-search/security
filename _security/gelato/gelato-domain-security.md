---
api_specs:
- filename: gelato-ecommerce-api-openapi.yml
  format: yaml
  label: Gelato Ecommerce API
  slug: gelato-ecommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gelato/openapi/gelato-ecommerce-api-openapi.yml
- filename: gelato-orders-api-openapi.yml
  format: yaml
  label: Gelato Orders API
  slug: gelato-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gelato/openapi/gelato-orders-api-openapi.yml
- filename: gelato-prices-api-openapi.yml
  format: yaml
  label: Gelato Prices API
  slug: gelato-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gelato/openapi/gelato-prices-api-openapi.yml
- filename: gelato-product-catalog-api-openapi.yml
  format: yaml
  label: Gelato Product Catalog API
  slug: gelato-product-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gelato/openapi/gelato-product-catalog-api-openapi.yml
- filename: gelato-shipment-api-openapi.yml
  format: yaml
  label: Gelato Shipment API
  slug: gelato-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gelato/openapi/gelato-shipment-api-openapi.yml
- filename: gelato-stock-api-openapi.yml
  format: yaml
  label: Gelato Stock API
  slug: gelato-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gelato/openapi/gelato-stock-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gelato.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - twilio
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gelatoapis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 10:21:04 2027 GMT
  host: www.gelato.com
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
- cert_expires: Feb 22 10:22:13 2027 GMT
  host: dashboard.gelato.com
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
- cert_expires: Mar  6 12:10:39 2027 GMT
  host: order.gelatoapis.com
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
name: Gelato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gelato, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gelato
provider_slug: gelato
slug: gelato-domain-security
source_filename: gelato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gelato.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 10:21:04 2027 GMT\n  hsts: null\n- host: dashboard.gelato.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 10:22:13 2027 GMT\n  hsts: null\n- host: order.gelatoapis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:10:39 2027 GMT\n  hsts: null\ndomains:\n- domain: gelato.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazonaws.com\"\
  \n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gelatoapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gelato/security/gelato-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Print on Demand
- E-Commerce
- Fulfillment
- Distributed Production
- Order
---

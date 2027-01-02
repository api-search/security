---
api_specs:
- filename: byrd-account-api-openapi.yml
  format: yaml
  label: Byrd Account API
  slug: byrd-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byrd/openapi/byrd-account-api-openapi.yml
- filename: byrd-authentication-api-openapi.yml
  format: yaml
  label: Byrd Authentication API
  slug: byrd-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byrd/openapi/byrd-authentication-api-openapi.yml
- filename: byrd-catalog-api-openapi.yml
  format: yaml
  label: Byrd Catalog API
  slug: byrd-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byrd/openapi/byrd-catalog-api-openapi.yml
- filename: byrd-inbound-api-openapi.yml
  format: yaml
  label: Byrd Inbound API
  slug: byrd-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byrd/openapi/byrd-inbound-api-openapi.yml
- filename: byrd-shipments-api-openapi.yml
  format: yaml
  label: Byrd Shipments API
  slug: byrd-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byrd/openapi/byrd-shipments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 iodef "mailto:incidents@getbyrd.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: getbyrd.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 10 03:17:40 2027 GMT
  host: www.getbyrd.com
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
- cert_expires: Jan 20 15:27:19 2027 GMT
  host: developers.getbyrd.com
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
- cert_expires: Feb  4 08:38:46 2027 GMT
  host: api.getbyrd.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Byrd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Byrd, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Byrd
provider_slug: byrd
slug: byrd-domain-security
source_filename: byrd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getbyrd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:17:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.getbyrd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:27:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getbyrd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 08:38:46 2027 GMT\n  hsts: null\ndomains:\n- domain: getbyrd.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 iodef \"mailto:incidents@getbyrd.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/byrd/security/byrd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Fulfillment
- Logistics
- 3PL
- Shipping
- Warehousing
- Order Management
- Inventory
- Returns
- Supply Chain
---

---
api_specs:
- filename: pax-markets-accountservice-api-openapi.yml
  format: yaml
  label: PAX Markets Account Service API
  slug: pax-markets-accountservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-accountservice-api-openapi.yml
- filename: pax-markets-compatibilityorderservice-api-openapi.yml
  format: yaml
  label: PAX Markets Compatibility Order Service API
  slug: pax-markets-compatibilityorderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-compatibilityorderservice-api-openapi.yml
- filename: pax-markets-lambda-api-openapi.yml
  format: yaml
  label: PAX Markets Lambda API
  slug: pax-markets-lambda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-lambda-api-openapi.yml
- filename: pax-markets-moneyservice-api-openapi.yml
  format: yaml
  label: PAX Markets Money Service API
  slug: pax-markets-moneyservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-moneyservice-api-openapi.yml
- filename: pax-markets-orderservice-api-openapi.yml
  format: yaml
  label: PAX Markets Order Service API
  slug: pax-markets-orderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-orderservice-api-openapi.yml
- filename: pax-markets-metadata-service-api-openapi.yml
  format: yaml
  label: PAX Markets Metadata Service API
  slug: pax-markets-metadata-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-metadata-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pax.markets
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: pax.markets
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PAX Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PAX Markets, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PAX Markets
provider_slug: pax-markets
slug: pax-markets-domain-security
source_filename: pax-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pax.markets\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pax.markets\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pax-markets/security/pax-markets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Trading
- Exchange
- Market Data
- WebSocket
- Fintech
- Low Latency
---

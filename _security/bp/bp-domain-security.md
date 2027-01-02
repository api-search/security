---
api_specs:
- filename: bp-cards-api-openapi.yml
  format: yaml
  label: BP Cards API
  slug: bp-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-cards-api-openapi.yml
- filename: bp-fueling-api-openapi.yml
  format: yaml
  label: BP Fueling API
  slug: bp-fueling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-fueling-api-openapi.yml
- filename: bp-openapiinvoices-api-openapi.yml
  format: yaml
  label: BP Open API Invoices API
  slug: bp-openapiinvoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-openapiinvoices-api-openapi.yml
- filename: bp-openapitransactions-api-openapi.yml
  format: yaml
  label: BP Open API Transactions API
  slug: bp-openapitransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-openapitransactions-api-openapi.yml
- filename: bp-sitediscovery-api-openapi.yml
  format: yaml
  label: BP Site Discovery API
  slug: bp-sitediscovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-sitediscovery-api-openapi.yml
- filename: bp-token-api-openapi.yml
  format: yaml
  label: BP Token API
  slug: bp-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-token-api-openapi.yml
- filename: bp-health-check-api-openapi.yml
  format: yaml
  label: BP Health Check API
  slug: bp-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-health-check-api-openapi.yml
- filename: bp-payment-method-api-openapi.yml
  format: yaml
  label: BP Payment Method API
  slug: bp-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bp/openapi/bp-payment-method-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issue "www.digicert.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bp.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - globalsign
  - google
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: www.bp.com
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
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: developer.fleet.bp.com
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
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developer.bp.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BP, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BP
provider_slug: bp
slug: bp-domain-security
source_filename: bp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\n- host: developer.fleet.bp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: false\n- host: developer.bp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: bp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"www.digicert.com\"\n  - 0 issuewild\
  \ \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bp/security/bp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Oil
- Gas
- Renewables
- Developer Platform
- Fleet Management
- Fuel Cards
- Mobility
- Retail Fuel
- EV Charging
- Oil and Gas
---

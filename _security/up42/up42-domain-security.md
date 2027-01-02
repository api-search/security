---
api_specs:
- filename: up42-catalog-api-openapi.yml
  format: yaml
  label: UP42 Catalog API
  slug: up42-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-catalog-api-openapi.yml
- filename: up42-orders-api-openapi.yml
  format: yaml
  label: UP42 Orders API
  slug: up42-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-orders-api-openapi.yml
- filename: up42-processing-api-openapi.yml
  format: yaml
  label: UP42 Processing API
  slug: up42-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-processing-api-openapi.yml
- filename: up42-stac-data-management-api-openapi.yml
  format: yaml
  label: UP42 STAC Data Management API
  slug: up42-stac-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-stac-data-management-api-openapi.yml
- filename: up42-storage-assets-api-openapi.yml
  format: yaml
  label: UP42 Storage Assets API
  slug: up42-storage-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-storage-assets-api-openapi.yml
- filename: up42-tasking-api-openapi.yml
  format: yaml
  label: UP42 Tasking API
  slug: up42-tasking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-tasking-api-openapi.yml
- filename: up42-webhooks-api-openapi.yml
  format: yaml
  label: UP42 Webhooks API
  slug: up42-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-webhooks-api-openapi.yml
- filename: up42-workspaces-account-api-openapi.yml
  format: yaml
  label: UP42 Workspaces & Account API
  slug: up42-workspaces-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up42/openapi/up42-workspaces-account-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: up42.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - postman
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Feb  2 13:58:55 2027 GMT
  host: up42.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 11:28:04 2027 GMT
  host: docs.up42.com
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
- cert_expires: Feb  9 11:28:04 2027 GMT
  host: api.up42.com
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
name: UP42 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UP42, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: UP42
provider_slug: up42
slug: up42-domain-security
source_filename: up42-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: up42.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:58:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.up42.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:28:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.up42.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:28:04 2027 GMT\n  hsts: null\ndomains:\n- domain: up42.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - postman\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/up42/security/up42-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Geospatial
- Earth Observation
- Satellite Imagery
- Remote Sensing
- STAC
- Tasking
- Catalog
- Airbus
---

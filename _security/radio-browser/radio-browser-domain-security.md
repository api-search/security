---
api_specs:
- filename: radio-browser-categories-api-openapi.yml
  format: yaml
  label: Radio Browser Categories API
  slug: radio-browser-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-browser/openapi/radio-browser-categories-api-openapi.yml
- filename: radio-browser-interactions-api-openapi.yml
  format: yaml
  label: Radio Browser Interactions API
  slug: radio-browser-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-browser/openapi/radio-browser-interactions-api-openapi.yml
- filename: radio-browser-service-api-openapi.yml
  format: yaml
  label: Radio Browser Service API
  slug: radio-browser-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-browser/openapi/radio-browser-service-api-openapi.yml
- filename: radio-browser-stations-api-openapi.yml
  format: yaml
  label: Radio Browser Stations API
  slug: radio-browser-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-browser/openapi/radio-browser-stations-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: radio-browser.info
  spf: false
hosts:
- cert_expires: Jan 30 02:53:47 2027 GMT
  host: www.radio-browser.info
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 25 20:33:40 2027 GMT
  host: api.radio-browser.info
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 16:33:55 2027 GMT
  host: de1.api.radio-browser.info
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Radio Browser Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radio Browser, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Radio Browser
provider_slug: radio-browser
slug: radio-browser-domain-security
source_filename: radio-browser-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.radio-browser.info\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:53:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.radio-browser.info\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:33:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: de1.api.radio-browser.info\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:33:55 2027 GMT\n  hsts: null\ndomains:\n- domain: radio-browser.info\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radio-browser/security/radio-browser-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Music
- Radio
- Streaming
- Open Source
- Open Data
- Community
- Public APIs
- AGPL
---

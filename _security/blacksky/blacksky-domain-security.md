---
api_specs:
- filename: blacksky-budgets-api-openapi.yml
  format: yaml
  label: BlackSky Budgets API
  slug: blacksky-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-budgets-api-openapi.yml
- filename: blacksky-catalog-api-openapi.yml
  format: yaml
  label: BlackSky Catalog API
  slug: blacksky-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-catalog-api-openapi.yml
- filename: blacksky-data-management-api-openapi.yml
  format: yaml
  label: BlackSky Data management API
  slug: blacksky-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-data-management-api-openapi.yml
- filename: blacksky-eulas-api-openapi.yml
  format: yaml
  label: BlackSky EULAs API
  slug: blacksky-eulas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-eulas-api-openapi.yml
- filename: blacksky-geometries-api-openapi.yml
  format: yaml
  label: BlackSky Geometries API
  slug: blacksky-geometries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-geometries-api-openapi.yml
- filename: blacksky-glossary-api-openapi.yml
  format: yaml
  label: BlackSky Glossary API
  slug: blacksky-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-glossary-api-openapi.yml
- filename: blacksky-orders-api-openapi.yml
  format: yaml
  label: BlackSky Orders API
  slug: blacksky-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-orders-api-openapi.yml
- filename: blacksky-processing-api-openapi.yml
  format: yaml
  label: BlackSky Processing API
  slug: blacksky-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-processing-api-openapi.yml
- filename: blacksky-tasking-api-openapi.yml
  format: yaml
  label: BlackSky Tasking API
  slug: blacksky-tasking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blacksky/openapi/blacksky-tasking-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: blacksky.com
  spf: true
hosts:
- cert_expires: Jan 31 19:48:10 2027 GMT
  host: blacksky.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: tasking.blacksky.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.blacksky.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BlackSky Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlackSky, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BlackSky
provider_slug: blacksky
slug: blacksky-domain-security
source_filename: blacksky-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blacksky.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:48:10 2027 GMT\n  hsts: false\n- host: tasking.blacksky.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.blacksky.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: blacksky.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blacksky/security/blacksky-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Earth Observation
- Satellite Imagery
- Remote Sensing
- Geospatial Intelligence
- Space
- ISR
- Intelligence Surveillance Reconnaissance
- Tasking
- AI Analytics
- Object Detection
- Defense
- Monitoring
- Spectra
- Gen-3
- NYSE BKSY
---

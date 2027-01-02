---
api_specs:
- filename: flyfrugal-fyi-calendar-api-openapi.yml
  format: yaml
  label: Fly Frugal Calendar API
  slug: flyfrugal-fyi-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyfrugal-fyi/openapi/flyfrugal-fyi-calendar-api-openapi.yml
- filename: flyfrugal-fyi-catalog-api-openapi.yml
  format: yaml
  label: Fly Frugal Catalog API
  slug: flyfrugal-fyi-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyfrugal-fyi/openapi/flyfrugal-fyi-catalog-api-openapi.yml
- filename: flyfrugal-fyi-deals-api-openapi.yml
  format: yaml
  label: Fly Frugal Deals API
  slug: flyfrugal-fyi-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyfrugal-fyi/openapi/flyfrugal-fyi-deals-api-openapi.yml
- filename: flyfrugal-fyi-history-api-openapi.yml
  format: yaml
  label: Fly Frugal History API
  slug: flyfrugal-fyi-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyfrugal-fyi/openapi/flyfrugal-fyi-history-api-openapi.yml
- filename: flyfrugal-fyi-itineraries-api-openapi.yml
  format: yaml
  label: Fly Frugal Itineraries API
  slug: flyfrugal-fyi-itineraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyfrugal-fyi/openapi/flyfrugal-fyi-itineraries-api-openapi.yml
- filename: flyfrugal-fyi-weather-api-openapi.yml
  format: yaml
  label: Fly Frugal Weather API
  slug: flyfrugal-fyi-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyfrugal-fyi/openapi/flyfrugal-fyi-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flyfrugal.fyi
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 00:02:05 2027 GMT
  host: flyfrugal.fyi
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fly Frugal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fly Frugal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fly Frugal
provider_slug: flyfrugal-fyi
slug: flyfrugal-fyi-domain-security
source_filename: flyfrugal-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flyfrugal.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 00:02:05 2027 GMT\n  hsts: false\ndomains:\n- domain: flyfrugal.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flyfrugal-fyi/security/flyfrugal-fyi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Data
- MCP
- Flight Deals
- Company
---

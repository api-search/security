---
api_specs:
- filename: dat-freight-booknow-api-openapi.yml
  format: yaml
  label: DAT Freight & Analytics BookNow API
  slug: dat-freight-booknow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dat-freight/openapi/dat-freight-booknow-api-openapi.yml
- filename: dat-freight-freight-posting-api-openapi.yml
  format: yaml
  label: DAT Freight & Analytics Freight Posting API
  slug: dat-freight-freight-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dat-freight/openapi/dat-freight-freight-posting-api-openapi.yml
- filename: dat-freight-identity-api-openapi.yml
  format: yaml
  label: DAT Freight & Analytics Identity API
  slug: dat-freight-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dat-freight/openapi/dat-freight-identity-api-openapi.yml
- filename: dat-freight-load-board-search-api-openapi.yml
  format: yaml
  label: DAT Freight & Analytics Load Board Search API
  slug: dat-freight-load-board-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dat-freight/openapi/dat-freight-load-board-search-api-openapi.yml
- filename: dat-freight-rateview-api-openapi.yml
  format: yaml
  label: DAT Freight & Analytics RateView API
  slug: dat-freight-rateview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dat-freight/openapi/dat-freight-rateview-api-openapi.yml
- filename: dat-freight-tracking-api-openapi.yml
  format: yaml
  label: DAT Freight & Analytics Tracking API
  slug: dat-freight-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dat-freight/openapi/dat-freight-tracking-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: dat.com
  spf: true
hosts:
- cert_expires: Jan 15 15:19:08 2027 GMT
  host: www.dat.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 14 11:48:37 2027 GMT
  host: developer.dat.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 05:15:09 2027 GMT
  host: identity.api.dat.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DAT Freight & Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DAT Freight & Analytics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DAT Freight & Analytics
provider_slug: dat-freight
slug: dat-freight-domain-security
source_filename: dat-freight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 15:19:08 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.dat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 11:48:37 2027 GMT\n  hsts: null\n- host: identity.api.dat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:15:09 2027 GMT\n  hsts: null\ndomains:\n- domain: dat.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dat-freight/security/dat-freight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- Trucking
- Load Board
- Logistics
- Freight Rates
- Rate View
- Supply Chain
- Transportation
- Analytics
---

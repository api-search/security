---
api_specs:
- filename: airport-gap-airports-api-openapi.yml
  format: yaml
  label: Airport Gap Airports API
  slug: airport-gap-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-gap/openapi/airport-gap-airports-api-openapi.yml
- filename: airport-gap-distance-api-openapi.yml
  format: yaml
  label: Airport Gap Distance API
  slug: airport-gap-distance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-gap/openapi/airport-gap-distance-api-openapi.yml
- filename: airport-gap-favorites-api-openapi.yml
  format: yaml
  label: Airport Gap Favorites API
  slug: airport-gap-favorites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-gap/openapi/airport-gap-favorites-api-openapi.yml
- filename: airport-gap-tokens-api-openapi.yml
  format: yaml
  label: Airport Gap Tokens API
  slug: airport-gap-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-gap/openapi/airport-gap-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airportgap.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 13:20:50 2027 GMT
  host: airportgap.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Airport Gap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airport Gap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Airport Gap
provider_slug: airport-gap
slug: airport-gap-domain-security
source_filename: airport-gap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: airportgap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 13:20:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: airportgap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airport-gap/security/airport-gap-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Airports
- Aviation
- Transportation
- IATA
- ICAO
- Distance Calculation
- Geolocation
---

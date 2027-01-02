---
api_specs:
- filename: geocodio-lists-api-openapi.yml
  format: yaml
  label: Geocodio Lists API
  slug: geocodio-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-lists-api-openapi.yml
- filename: geocodio-distance-api-openapi.yml
  format: yaml
  label: Geocodio Distance API
  slug: geocodio-distance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-distance-api-openapi.yml
- filename: geocodio-distance-jobs-api-openapi.yml
  format: yaml
  label: Geocodio Distance Jobs API
  slug: geocodio-distance-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-distance-jobs-api-openapi.yml
- filename: geocodio-distance-matrix-api-openapi.yml
  format: yaml
  label: Geocodio Distance Matrix API
  slug: geocodio-distance-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-distance-matrix-api-openapi.yml
- filename: geocodio-geocode-api-openapi.yml
  format: yaml
  label: Geocodio Geocode API
  slug: geocodio-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-geocode-api-openapi.yml
- filename: geocodio-reverse-api-openapi.yml
  format: yaml
  label: Geocodio Reverse API
  slug: geocodio-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-reverse-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geocod.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Jan 29 21:43:25 2027 GMT
  host: www.geocod.io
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
- cert_expires: Mar 12 05:10:45 2027 GMT
  host: api.geocod.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 05:11:47 2027 GMT
  host: api.enterprise.geocod.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Geocodio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geocodio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Geocodio
provider_slug: geocodio
slug: geocodio-domain-security
source_filename: geocodio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geocod.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:43:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.geocod.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 05:10:45 2027 GMT\n  hsts: false\n- host: api.enterprise.geocod.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 05:11:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: geocod.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geocodio/security/geocodio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Geocoding
- Reverse Geocoding
- Addresses
- Data Append
- Census
- Geospatial
---

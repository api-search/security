---
api_specs:
- filename: pelias-autocomplete-api-openapi.yml
  format: yaml
  label: Pelias Autocomplete API
  slug: pelias-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pelias/openapi/pelias-autocomplete-api-openapi.yml
- filename: pelias-forward-geocoding-api-openapi.yml
  format: yaml
  label: Pelias Forward Geocoding API
  slug: pelias-forward-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pelias/openapi/pelias-forward-geocoding-api-openapi.yml
- filename: pelias-place-lookup-api-openapi.yml
  format: yaml
  label: Pelias Place Lookup API
  slug: pelias-place-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pelias/openapi/pelias-place-lookup-api-openapi.yml
- filename: pelias-reverse-geocoding-api-openapi.yml
  format: yaml
  label: Pelias Reverse Geocoding API
  slug: pelias-reverse-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pelias/openapi/pelias-reverse-geocoding-api-openapi.yml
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
  domain: pelias.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geocode.earth
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 22 23:59:59 2027 GMT
  host: pelias.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.geocode.earth
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pelias Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pelias, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Pelias
provider_slug: pelias
slug: pelias-domain-security
source_filename: pelias-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pelias.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: false\n- host: api.geocode.earth\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pelias.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: geocode.earth\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pelias/security/pelias-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Geocoding
- Reverse Geocoding
- Geospatial
- Open Source
- Elasticsearch
- OpenStreetMap
- Addresses
- Places
- Autocomplete
---

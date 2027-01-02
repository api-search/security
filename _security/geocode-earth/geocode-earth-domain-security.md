---
api_specs:
- filename: geocode-earth-forward-api-openapi.yml
  format: yaml
  label: Geocode Earth Forward API
  slug: geocode-earth-forward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocode-earth/openapi/geocode-earth-forward-api-openapi.yml
- filename: geocode-earth-place-api-openapi.yml
  format: yaml
  label: Geocode Earth Place API
  slug: geocode-earth-place-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocode-earth/openapi/geocode-earth-place-api-openapi.yml
- filename: geocode-earth-reverse-api-openapi.yml
  format: yaml
  label: Geocode Earth Reverse API
  slug: geocode-earth-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocode-earth/openapi/geocode-earth-reverse-api-openapi.yml
description: ''
domains:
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
- cert_expires: Mar 13 17:14:05 2027 GMT
  host: geocode.earth
  hsts: true
  hsts_max_age: 31536000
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
name: Geocode Earth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geocode Earth, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Geocode Earth
provider_slug: geocode-earth
slug: geocode-earth-domain-security
source_filename: geocode-earth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geocode.earth\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 17:14:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.geocode.earth\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geocode.earth\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geocode-earth/security/geocode-earth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Geocoding
- Address Autocomplete
- Reverse Geocoding
- Mapping
- Pelias
- Open Data
---

---
api_specs:
- filename: googlemapsapi-io-b2b-contact-enrichment-api-openapi.yml
  format: yaml
  label: PlacesData B2B Contact Enrichment API
  slug: googlemapsapi-io-b2b-contact-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-b2b-contact-enrichment-api-openapi.yml
- filename: googlemapsapi-io-business-details-media-api-openapi.yml
  format: yaml
  label: PlacesData Business Details & Media API
  slug: googlemapsapi-io-business-details-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-business-details-media-api-openapi.yml
- filename: googlemapsapi-io-geocoding-autocomplete-api-openapi.yml
  format: yaml
  label: PlacesData Geocoding & Autocomplete API
  slug: googlemapsapi-io-geocoding-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-geocoding-autocomplete-api-openapi.yml
- filename: googlemapsapi-io-place-search-discovery-api-openapi.yml
  format: yaml
  label: PlacesData Place Search & Discovery API
  slug: googlemapsapi-io-place-search-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-place-search-discovery-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: googlemapsapi.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 15:59:25 2027 GMT
  host: googlemapsapi.io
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
name: PlacesData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlacesData, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PlacesData
provider_slug: googlemapsapi-io
slug: googlemapsapi-io-domain-security
source_filename: googlemapsapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: googlemapsapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:59:25 2027 GMT\n  hsts: false\ndomains:\n- domain: googlemapsapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/googlemapsapi-io/security/googlemapsapi-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Google Maps
- Places
- Local Business Data
- Reviews
- Lead Generation
- Geocoding
- MCP
---

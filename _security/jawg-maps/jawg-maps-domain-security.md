---
api_specs:
- filename: jawg-maps-isochrone-api-openapi.yml
  format: yaml
  label: Jawg Maps Isochrone API
  slug: jawg-maps-isochrone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawg-maps/openapi/jawg-maps-isochrone-api-openapi.yml
- filename: jawg-maps-matrix-api-openapi.yml
  format: yaml
  label: Jawg Maps Matrix API
  slug: jawg-maps-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawg-maps/openapi/jawg-maps-matrix-api-openapi.yml
- filename: jawg-maps-places-api-openapi.yml
  format: yaml
  label: Jawg Maps Places API
  slug: jawg-maps-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawg-maps/openapi/jawg-maps-places-api-openapi.yml
- filename: jawg-maps-routing-api-openapi.yml
  format: yaml
  label: Jawg Maps Routing API
  slug: jawg-maps-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawg-maps/openapi/jawg-maps-routing-api-openapi.yml
- filename: jawg-maps-static-maps-api-openapi.yml
  format: yaml
  label: Jawg Maps Static Maps API
  slug: jawg-maps-static-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawg-maps/openapi/jawg-maps-static-maps-api-openapi.yml
- filename: jawg-maps-styles-api-openapi.yml
  format: yaml
  label: Jawg Maps Styles API
  slug: jawg-maps-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawg-maps/openapi/jawg-maps-styles-api-openapi.yml
- filename: jawg-maps-tiles-api-openapi.yml
  format: yaml
  label: Jawg Maps Tiles API
  slug: jawg-maps-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawg-maps/openapi/jawg-maps-tiles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:tls-abuse@jawg.io"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org;validationmethods=dns-01"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jawg.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  5 20:00:17 2027 GMT
  host: www.jawg.io
  hsts: false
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
- cert_expires: Feb  4 11:10:52 2027 GMT
  host: tile.jawg.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 11:10:52 2027 GMT
  host: api.jawg.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jawg Maps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jawg Maps, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jawg Maps
provider_slug: jawg-maps
slug: jawg-maps-domain-security
source_filename: jawg-maps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jawg.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:00:17 2027 GMT\n  hsts: false\n- host: tile.jawg.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:10:52 2027 GMT\n  hsts: null\n- host: api.jawg.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:10:52 2027 GMT\n  hsts: null\ndomains:\n- domain: jawg.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:tls-abuse@jawg.io\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org;validationmethods=dns-01\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  -\
  \ stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jawg-maps/security/jawg-maps-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Maps
- Geospatial
- Tiles
- Geocoding
- Routing
- Location
---

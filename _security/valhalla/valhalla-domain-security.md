---
api_specs:
- filename: valhalla-expansion-api-openapi.yml
  format: yaml
  label: Valhalla Expansion API
  slug: valhalla-expansion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-expansion-api-openapi.yml
- filename: valhalla-height-api-openapi.yml
  format: yaml
  label: Valhalla Height API
  slug: valhalla-height-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-height-api-openapi.yml
- filename: valhalla-isochrone-api-openapi.yml
  format: yaml
  label: Valhalla Isochrone API
  slug: valhalla-isochrone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-isochrone-api-openapi.yml
- filename: valhalla-locate-api-openapi.yml
  format: yaml
  label: Valhalla Locate API
  slug: valhalla-locate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-locate-api-openapi.yml
- filename: valhalla-optimized-route-api-openapi.yml
  format: yaml
  label: Valhalla Optimized Route API
  slug: valhalla-optimized-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-optimized-route-api-openapi.yml
- filename: valhalla-route-api-openapi.yml
  format: yaml
  label: Valhalla Route API
  slug: valhalla-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-route-api-openapi.yml
- filename: valhalla-sources-to-targets-api-openapi.yml
  format: yaml
  label: Valhalla Sources To Targets API
  slug: valhalla-sources-to-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-sources-to-targets-api-openapi.yml
- filename: valhalla-status-api-openapi.yml
  format: yaml
  label: Valhalla Status API
  slug: valhalla-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-status-api-openapi.yml
- filename: valhalla-tile-api-openapi.yml
  format: yaml
  label: Valhalla Tile API
  slug: valhalla-tile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-tile-api-openapi.yml
- filename: valhalla-trace-attributes-api-openapi.yml
  format: yaml
  label: Valhalla Trace Attributes API
  slug: valhalla-trace-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-trace-attributes-api-openapi.yml
- filename: valhalla-trace-route-api-openapi.yml
  format: yaml
  label: Valhalla Trace Route API
  slug: valhalla-trace-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valhalla/openapi/valhalla-trace-route-api-openapi.yml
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
  domain: openstreetmap.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 02:57:16 2027 GMT
  host: valhalla1.openstreetmap.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Valhalla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valhalla, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Valhalla
provider_slug: valhalla
slug: valhalla-domain-security
source_filename: valhalla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: valhalla1.openstreetmap.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 02:57:16 2027 GMT\n  hsts: null\ndomains:\n- domain: openstreetmap.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valhalla/security/valhalla-domain-security.yml
summary_line: TLSv1.3
tags:
- Routing
- Navigation
- OpenStreetMap
- Mapping
- Geospatial
- Directions
- Isochrones
- Travel
- Transportation
- Open Source
---

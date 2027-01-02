---
api_specs:
- filename: openrouteservice-directions-api-openapi.yml
  format: yaml
  label: OpenRouteService Directions API
  slug: openrouteservice-directions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-directions-api-openapi.yml
- filename: openrouteservice-elevation-api-openapi.yml
  format: yaml
  label: OpenRouteService Elevation API
  slug: openrouteservice-elevation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-elevation-api-openapi.yml
- filename: openrouteservice-geocoding-api-openapi.yml
  format: yaml
  label: OpenRouteService Geocoding API
  slug: openrouteservice-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-geocoding-api-openapi.yml
- filename: openrouteservice-health-api-openapi.yml
  format: yaml
  label: OpenRouteService Health API
  slug: openrouteservice-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-health-api-openapi.yml
- filename: openrouteservice-isochrones-api-openapi.yml
  format: yaml
  label: OpenRouteService Isochrones API
  slug: openrouteservice-isochrones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-isochrones-api-openapi.yml
- filename: openrouteservice-matrix-api-openapi.yml
  format: yaml
  label: OpenRouteService Matrix API
  slug: openrouteservice-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-matrix-api-openapi.yml
- filename: openrouteservice-optimization-api-openapi.yml
  format: yaml
  label: OpenRouteService Optimization API
  slug: openrouteservice-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-optimization-api-openapi.yml
- filename: openrouteservice-poi-api-openapi.yml
  format: yaml
  label: OpenRouteService POI API
  slug: openrouteservice-poi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-poi-api-openapi.yml
- filename: openrouteservice-snapping-api-openapi.yml
  format: yaml
  label: OpenRouteService Snapping API
  slug: openrouteservice-snapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouteservice/openapi/openrouteservice-snapping-api-openapi.yml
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
  domain: heigit.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openrouteservice.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 03:28:45 2027 GMT
  host: heigit.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 20:00:44 2027 GMT
  host: openrouteservice.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  7 19:37:31 2027 GMT
  host: api.openrouteservice.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenRouteService Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenRouteService, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenRouteService
provider_slug: openrouteservice
slug: openrouteservice-domain-security
source_filename: openrouteservice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heigit.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:28:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: openrouteservice.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.openrouteservice.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 19:37:31 2027 GMT\n  hsts: null\ndomains:\n- domain: heigit.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: openrouteservice.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openrouteservice/security/openrouteservice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Routing
- Geospatial
- Directions
- Isochrones
- Matrix
- Geocoding
- Elevation
- Optimization
- OpenStreetMap
- Navigation
- Logistics
- Humanitarian
---

---
api_specs:
- filename: mapbox-activity-api-openapi.yml
  format: yaml
  label: Mapbox Activity API
  slug: mapbox-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapbox/openapi/mapbox-activity-api-openapi.yml
- filename: mapbox-mapbox-tiling-service-api-api-openapi.yml
  format: yaml
  label: Mapbox Tiling Service API
  slug: mapbox-mapbox-tiling-service-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapbox/openapi/mapbox-mapbox-tiling-service-api-api-openapi.yml
- filename: mapbox-tilesets-api-openapi.yml
  format: yaml
  label: Mapbox Tilesets API
  slug: mapbox-tilesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapbox/openapi/mapbox-tilesets-api-openapi.yml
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
  domain: mapbox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jun 12 22:06:31 2027 GMT
  host: www.mapbox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: docs.mapbox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: api.mapbox.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mapbox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mapbox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mapbox
provider_slug: mapbox
slug: mapbox-domain-security
source_filename: mapbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mapbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 12 22:06:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mapbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mapbox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mapbox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mapbox/security/mapbox-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Mapping
- Maps
- Geospatial
- Location
- Geocoding
- Routing
---

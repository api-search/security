---
api_specs:
- filename: aaravunmannedsystems-3dtiles-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) 3dtiles API
  slug: aaravunmannedsystems-3dtiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-3dtiles-api-openapi.yml
- filename: aaravunmannedsystems-altitude-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Altitude API
  slug: aaravunmannedsystems-altitude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-altitude-api-openapi.yml
- filename: aaravunmannedsystems-cesium-terrain-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Cesium Terrain API
  slug: aaravunmannedsystems-cesium-terrain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-cesium-terrain-api-openapi.yml
- filename: aaravunmannedsystems-cv-tiles-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Cv Tiles API
  slug: aaravunmannedsystems-cv-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-cv-tiles-api-openapi.yml
- filename: aaravunmannedsystems-histogram-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Histogram API
  slug: aaravunmannedsystems-histogram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-histogram-api-openapi.yml
- filename: aaravunmannedsystems-mbtiles-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Mbtiles API
  slug: aaravunmannedsystems-mbtiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-mbtiles-api-openapi.yml
- filename: aaravunmannedsystems-ortho-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Ortho API
  slug: aaravunmannedsystems-ortho-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-ortho-api-openapi.yml
- filename: aaravunmannedsystems-ping-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Ping API
  slug: aaravunmannedsystems-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-ping-api-openapi.yml
- filename: aaravunmannedsystems-terrain-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Terrain API
  slug: aaravunmannedsystems-terrain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-terrain-api-openapi.yml
- filename: aaravunmannedsystems-vector-api-openapi.yml
  format: yaml
  label: Aarav Unmanned Systems (Aereo) Vector API
  slug: aaravunmannedsystems-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aaravunmannedsystems/openapi/aaravunmannedsystems-vector-api-openapi.yml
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
  domain: aereo.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 26 16:56:46 2027 GMT
  host: aereo.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: cloud.aereo.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: tiles.aereo.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aarav Unmanned Systems (Aereo) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aarav Unmanned Systems (Aereo), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aarav Unmanned Systems (Aereo)
provider_slug: aaravunmannedsystems
slug: aaravunmannedsystems-domain-security
source_filename: aaravunmannedsystems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aereo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 16:56:46 2027 GMT\n  hsts: false\n- host: cloud.aereo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: false\n- host: tiles.aereo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aereo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aaravunmannedsystems/security/aaravunmannedsystems-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Drones
- UAV
- Geospatial
- Mapping
- Remote Sensing
- Surveying
- Mining
- Agriculture
- Satellite Imagery
- Analytics
- India
---

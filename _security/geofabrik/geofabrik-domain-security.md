---
api_specs:
- filename: geofabrik-downloads-api-openapi.yml
  format: yaml
  label: Geofabrik Downloads API
  slug: geofabrik-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geofabrik/openapi/geofabrik-downloads-api-openapi.yml
- filename: geofabrik-index-api-openapi.yml
  format: yaml
  label: Geofabrik Index API
  slug: geofabrik-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geofabrik/openapi/geofabrik-index-api-openapi.yml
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
  domain: geofabrik.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: overpass-api.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 15:27:58 2027 GMT
  host: www.geofabrik.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 14:36:16 2027 GMT
  host: overpass-api.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: nominatim.geofabrik.de
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Geofabrik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geofabrik, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Geofabrik
provider_slug: geofabrik
slug: geofabrik-domain-security
source_filename: geofabrik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geofabrik.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:27:58 2027 GMT\n  hsts: false\n- host: overpass-api.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:36:16 2027 GMT\n  hsts: false\n- host: nominatim.geofabrik.de\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: geofabrik.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: overpass-api.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geofabrik/security/geofabrik-domain-security.yml
summary_line: TLSv1.3
tags:
- OpenStreetMap
- Geospatial
- GIS
- Maps
- Downloads
- OSM
- Routing
- Geocoding
---

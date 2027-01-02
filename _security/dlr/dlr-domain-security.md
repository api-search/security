---
api_specs:
- filename: dlr-capabilities-api-openapi.yml
  format: yaml
  label: DLR Capabilities API
  slug: dlr-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlr/openapi/dlr-capabilities-api-openapi.yml
- filename: dlr-data-api-openapi.yml
  format: yaml
  label: DLR Data API
  slug: dlr-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlr/openapi/dlr-data-api-openapi.yml
- filename: dlr-stac-api-openapi.yml
  format: yaml
  label: DLR STAC API
  slug: dlr-stac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dlr/openapi/dlr-stac-api-openapi.yml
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
  domain: dlr.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: May 10 14:08:28 2027 GMT
  host: www.dlr.de
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:40:29 2027 GMT
  host: geoservice.dlr.de
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 27 15:15:08 2027 GMT
  host: eoweb.dlr.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DLR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DLR, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DLR
provider_slug: dlr
slug: dlr-domain-security
source_filename: dlr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dlr.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 14:08:28 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: geoservice.dlr.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 23:40:29 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: eoweb.dlr.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 27 15:15:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dlr.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/dlr/security/dlr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Earth Observation
- Remote Sensing
- Satellite Data
- Geospatial
- Aerospace
- Open Data
- OGC
- STAC
- Atmospheric Science
- Digital Elevation Models
---

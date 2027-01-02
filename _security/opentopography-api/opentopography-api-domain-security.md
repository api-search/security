---
api_specs:
- filename: opentopography-api-public-api-openapi.yml
  format: yaml
  label: OpenTopography API Public API
  slug: opentopography-api-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentopography-api/openapi/opentopography-api-public-api-openapi.yml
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
  domain: opentopography.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 04:41:31 2027 GMT
  host: opentopography.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 07:36:50 2027 GMT
  host: portal.opentopography.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenTopography API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenTopography API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: OpenTopography API
provider_slug: opentopography-api
slug: opentopography-api-domain-security
source_filename: opentopography-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentopography.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 04:41:31 2027 GMT\n  hsts: false\n- host: portal.opentopography.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:36:50 2027 GMT\n  hsts: false\ndomains:\n- domain: opentopography.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opentopography-api/security/opentopography-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- DEM
- Data
- Elevation
- Geospatial
- LiDAR
- Topographical
- Topography
---

---
api_specs:
- filename: nasa-firms-area-fire-detections-api-openapi.yml
  format: yaml
  label: NASA FIRMS Area Fire Detections API
  slug: nasa-firms-area-fire-detections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-firms/openapi/nasa-firms-area-fire-detections-api-openapi.yml
- filename: nasa-firms-data-availability-api-openapi.yml
  format: yaml
  label: NASA FIRMS Data Availability API
  slug: nasa-firms-data-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-firms/openapi/nasa-firms-data-availability-api-openapi.yml
- filename: nasa-firms-kml-fire-footprints-api-openapi.yml
  format: yaml
  label: NASA FIRMS KML Fire Footprints API
  slug: nasa-firms-kml-fire-footprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-firms/openapi/nasa-firms-kml-fire-footprints-api-openapi.yml
- filename: nasa-firms-missing-data-api-openapi.yml
  format: yaml
  label: NASA FIRMS Missing Data API
  slug: nasa-firms-missing-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-firms/openapi/nasa-firms-missing-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nasa.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - webex
hosts:
- cert_expires: Mar  4 01:23:37 2027 GMT
  host: firms.modaps.eosdis.nasa.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NASA FIRMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NASA FIRMS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NASA FIRMS
provider_slug: nasa-firms
slug: nasa-firms-domain-security
source_filename: nasa-firms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firms.modaps.eosdis.nasa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 01:23:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nasa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nasa-firms/security/nasa-firms-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- NASA
- Fire Detection
- Satellite
- MODIS
- VIIRS
- Remote Sensing
- Open Data
- Environmental
- Geospatial
- Science
---

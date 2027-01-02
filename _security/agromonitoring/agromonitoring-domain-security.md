---
api_specs:
- filename: agromonitoring-ndvi-history-api-openapi.yml
  format: yaml
  label: Agromonitoring NDVI History API
  slug: agromonitoring-ndvi-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agromonitoring/openapi/agromonitoring-ndvi-history-api-openapi.yml
- filename: agromonitoring-polygons-api-openapi.yml
  format: yaml
  label: Agromonitoring Polygons API
  slug: agromonitoring-polygons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agromonitoring/openapi/agromonitoring-polygons-api-openapi.yml
- filename: agromonitoring-satellite-imagery-api-openapi.yml
  format: yaml
  label: Agromonitoring Satellite Imagery API
  slug: agromonitoring-satellite-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agromonitoring/openapi/agromonitoring-satellite-imagery-api-openapi.yml
- filename: agromonitoring-soil-api-openapi.yml
  format: yaml
  label: Agromonitoring Soil API
  slug: agromonitoring-soil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agromonitoring/openapi/agromonitoring-soil-api-openapi.yml
- filename: agromonitoring-uv-index-api-openapi.yml
  format: yaml
  label: Agromonitoring UV Index API
  slug: agromonitoring-uv-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agromonitoring/openapi/agromonitoring-uv-index-api-openapi.yml
- filename: agromonitoring-weather-api-openapi.yml
  format: yaml
  label: Agromonitoring Weather API
  slug: agromonitoring-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agromonitoring/openapi/agromonitoring-weather-api-openapi.yml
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
  domain: agromonitoring.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 17:09:11 2027 GMT
  host: www.agromonitoring.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 17:09:11 2027 GMT
  host: agromonitoring.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 08:32:23 2027 GMT
  host: api.agromonitoring.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agromonitoring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agromonitoring, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Agromonitoring
provider_slug: agromonitoring
slug: agromonitoring-domain-security
source_filename: agromonitoring-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agromonitoring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:09:11 2027 GMT\n  hsts: false\n- host: agromonitoring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:09:11 2027 GMT\n  hsts: false\n- host: api.agromonitoring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 08:32:23 2027 GMT\n  hsts: false\ndomains:\n- domain: agromonitoring.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agromonitoring/security/agromonitoring-domain-security.yml
summary_line: TLSv1.3
tags:
- Agriculture
- Satellite Imagery
- Vegetation Indices
- Weather
- Precision Agriculture
- Remote Sensing
---

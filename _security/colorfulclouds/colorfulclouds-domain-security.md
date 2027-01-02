---
api_specs:
- filename: colorfulclouds-air-quality-api-openapi.yml
  format: yaml
  label: ColorfulClouds Air Quality API
  slug: colorfulclouds-air-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colorfulclouds/openapi/colorfulclouds-air-quality-api-openapi.yml
- filename: colorfulclouds-alerts-api-openapi.yml
  format: yaml
  label: ColorfulClouds Alerts API
  slug: colorfulclouds-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colorfulclouds/openapi/colorfulclouds-alerts-api-openapi.yml
- filename: colorfulclouds-forecast-api-openapi.yml
  format: yaml
  label: ColorfulClouds Forecast API
  slug: colorfulclouds-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colorfulclouds/openapi/colorfulclouds-forecast-api-openapi.yml
- filename: colorfulclouds-precipitation-map-api-openapi.yml
  format: yaml
  label: ColorfulClouds Precipitation Map API
  slug: colorfulclouds-precipitation-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colorfulclouds/openapi/colorfulclouds-precipitation-map-api-openapi.yml
- filename: colorfulclouds-realtime-api-openapi.yml
  format: yaml
  label: ColorfulClouds Realtime API
  slug: colorfulclouds-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colorfulclouds/openapi/colorfulclouds-realtime-api-openapi.yml
- filename: colorfulclouds-weather-api-openapi.yml
  format: yaml
  label: ColorfulClouds Weather API
  slug: colorfulclouds-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colorfulclouds/openapi/colorfulclouds-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: caiyunapp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: caiyunapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: docs.caiyunapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: api.caiyunapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ColorfulClouds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ColorfulClouds, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ColorfulClouds
provider_slug: colorfulclouds
slug: colorfulclouds-domain-security
source_filename: colorfulclouds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: caiyunapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: false\n- host: docs.caiyunapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: null\n- host: api.caiyunapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: caiyunapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/colorfulclouds/security/colorfulclouds-domain-security.yml
summary_line: TLSv1.3
tags:
- Weather
- Forecasting
- Air Quality
- Precipitation
- Hyperlocal
- Geospatial
- China
---

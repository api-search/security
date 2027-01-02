---
api_specs:
- filename: meteosource-air-quality-data-api-locations-api-openapi.yml
  format: yaml
  label: MeteoSource Air Quality Data API Locations API
  slug: meteosource-air-quality-data-api-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteosource-air-quality-data-api/openapi/meteosource-air-quality-data-api-locations-api-openapi.yml
- filename: meteosource-air-quality-data-api-weather-api-openapi.yml
  format: yaml
  label: MeteoSource Air Quality Data API Weather API
  slug: meteosource-air-quality-data-api-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteosource-air-quality-data-api/openapi/meteosource-air-quality-data-api-weather-api-openapi.yml
- filename: meteosource-air-quality-data-api-weather-maps-api-openapi.yml
  format: yaml
  label: MeteoSource Air Quality Data API Weather maps API
  slug: meteosource-air-quality-data-api-weather-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteosource-air-quality-data-api/openapi/meteosource-air-quality-data-api-weather-maps-api-openapi.yml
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
  domain: meteosource.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 08:36:43 2027 GMT
  host: www.meteosource.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MeteoSource Air Quality Data API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MeteoSource Air Quality Data API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MeteoSource Air Quality Data API
provider_slug: meteosource-air-quality-data-api
slug: meteosource-air-quality-data-api-domain-security
source_filename: meteosource-air-quality-data-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.meteosource.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:36:43 2027 GMT\n  hsts: false\ndomains:\n- domain: meteosource.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meteosource-air-quality-data-api/security/meteosource-air-quality-data-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Air Quality
- Environmental Data
- Forecasting
- Weather
---

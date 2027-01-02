---
api_specs:
- filename: open-meteo-air-quality-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Air Quality APIs API
  slug: open-meteo-air-quality-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-air-quality-apis-api-openapi.yml
- filename: open-meteo-climate-change-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Climate Change APIs API
  slug: open-meteo-climate-change-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-climate-change-apis-api-openapi.yml
- filename: open-meteo-elevation-api-api-openapi.yml
  format: yaml
  label: Open-Meteo Elevation API
  slug: open-meteo-elevation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-elevation-api-api-openapi.yml
- filename: open-meteo-ensemble-forecast-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Ensemble Forecast APIs API
  slug: open-meteo-ensemble-forecast-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-ensemble-forecast-apis-api-openapi.yml
- filename: open-meteo-flood-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Flood APIs API
  slug: open-meteo-flood-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-flood-apis-api-openapi.yml
- filename: open-meteo-historical-weather-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Historical Weather APIs API
  slug: open-meteo-historical-weather-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-historical-weather-apis-api-openapi.yml
- filename: open-meteo-marine-weather-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Marine Weather APIs API
  slug: open-meteo-marine-weather-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-marine-weather-apis-api-openapi.yml
- filename: open-meteo-seasonal-forecast-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Seasonal Forecast APIs API
  slug: open-meteo-seasonal-forecast-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-seasonal-forecast-apis-api-openapi.yml
- filename: open-meteo-weather-forecast-apis-api-openapi.yml
  format: yaml
  label: Open-Meteo Weather Forecast APIs API
  slug: open-meteo-weather-forecast-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-weather-forecast-apis-api-openapi.yml
- filename: open-meteo-search-api-openapi.yml
  format: yaml
  label: Open-Meteo Search API
  slug: open-meteo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-search-api-openapi.yml
- filename: open-meteo-get-api-openapi.yml
  format: yaml
  label: Open-Meteo Get API
  slug: open-meteo-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-meteo/openapi/open-meteo-get-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: open-meteo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 09:35:59 2027 GMT
  host: open-meteo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 22:42:15 2027 GMT
  host: api.open-meteo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 09:14:35 2027 GMT
  host: geocoding-api.open-meteo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Open-Meteo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open-Meteo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Open-Meteo
provider_slug: open-meteo
slug: open-meteo-domain-security
source_filename: open-meteo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: open-meteo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:35:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.open-meteo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:42:15 2027 GMT\n  hsts: false\n- host: geocoding-api.open-meteo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:14:35 2027 GMT\n  hsts: null\ndomains:\n- domain: open-meteo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\
  \n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-meteo/security/open-meteo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Weather
- Forecast
- Historical Weather
- Air Quality
- Marine
- Climate
- Open Source
- Free
---

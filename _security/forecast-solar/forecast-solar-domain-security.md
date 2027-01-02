---
api_specs:
- filename: forecast-solar-chart-api-openapi.yml
  format: yaml
  label: Forecast.Solar Chart API
  slug: forecast-solar-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-chart-api-openapi.yml
- filename: forecast-solar-clear-sky-api-openapi.yml
  format: yaml
  label: Forecast.Solar Clear sky API
  slug: forecast-solar-clear-sky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-clear-sky-api-openapi.yml
- filename: forecast-solar-forecast-api-openapi.yml
  format: yaml
  label: Forecast.Solar Forecast API
  slug: forecast-solar-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-forecast-api-openapi.yml
- filename: forecast-solar-history-api-openapi.yml
  format: yaml
  label: Forecast.Solar History API
  slug: forecast-solar-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-history-api-openapi.yml
- filename: forecast-solar-misc-api-openapi.yml
  format: yaml
  label: Forecast.Solar Misc API
  slug: forecast-solar-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-misc-api-openapi.yml
- filename: forecast-solar-professional-api-openapi.yml
  format: yaml
  label: Forecast.Solar Professional API
  slug: forecast-solar-professional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-professional-api-openapi.yml
- filename: forecast-solar-public-api-openapi.yml
  format: yaml
  label: Forecast.Solar Public API
  slug: forecast-solar-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-public-api-openapi.yml
- filename: forecast-solar-weather-api-openapi.yml
  format: yaml
  label: Forecast.Solar Weather API
  slug: forecast-solar-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecast-solar/openapi/forecast-solar-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: forecast.solar
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 03:44:46 2027 GMT
  host: forecast.solar
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 04:44:47 2027 GMT
  host: doc.forecast.solar
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 02:40:26 2027 GMT
  host: api.forecast.solar
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Forecast.Solar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forecast.Solar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Forecast.Solar
provider_slug: forecast-solar
slug: forecast-solar-domain-security
source_filename: forecast-solar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forecast.solar\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 03:44:46 2027 GMT\n  hsts: false\n- host: doc.forecast.solar\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:44:47 2027 GMT\n  hsts: false\n- host: api.forecast.solar\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  2 02:40:26 2027 GMT\n  hsts: false\ndomains:\n- domain: forecast.solar\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forecast-solar/security/forecast-solar-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Solar
- Forecast
- Renewable Energy
---

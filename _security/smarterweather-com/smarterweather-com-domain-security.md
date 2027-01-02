---
api_specs:
- filename: smarterweather-com-agriculture-api-openapi.yml
  format: yaml
  label: smarterweather-com Agriculture API
  slug: smarterweather-com-agriculture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-agriculture-api-openapi.yml
- filename: smarterweather-com-alerts-api-openapi.yml
  format: yaml
  label: smarterweather-com Alerts API
  slug: smarterweather-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-alerts-api-openapi.yml
- filename: smarterweather-com-climate-api-openapi.yml
  format: yaml
  label: smarterweather-com Climate API
  slug: smarterweather-com-climate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-climate-api-openapi.yml
- filename: smarterweather-com-geocode-api-openapi.yml
  format: yaml
  label: smarterweather-com Geocode API
  slug: smarterweather-com-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-geocode-api-openapi.yml
- filename: smarterweather-com-guidance-api-openapi.yml
  format: yaml
  label: smarterweather-com Guidance API
  slug: smarterweather-com-guidance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-guidance-api-openapi.yml
- filename: smarterweather-com-health-api-openapi.yml
  format: yaml
  label: smarterweather-com Health API
  slug: smarterweather-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-health-api-openapi.yml
- filename: smarterweather-com-meta-api-openapi.yml
  format: yaml
  label: smarterweather-com Meta API
  slug: smarterweather-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-meta-api-openapi.yml
- filename: smarterweather-com-observations-api-openapi.yml
  format: yaml
  label: smarterweather-com Observations API
  slug: smarterweather-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-observations-api-openapi.yml
- filename: smarterweather-com-products-api-openapi.yml
  format: yaml
  label: smarterweather-com Products API
  slug: smarterweather-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-products-api-openapi.yml
- filename: smarterweather-com-storms-api-openapi.yml
  format: yaml
  label: smarterweather-com Storms API
  slug: smarterweather-com-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-storms-api-openapi.yml
- filename: smarterweather-com-weather-api-openapi.yml
  format: yaml
  label: smarterweather-com Weather API
  slug: smarterweather-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterweather-com/openapi/smarterweather-com-weather-api-openapi.yml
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
  domain: smarterweather.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  3 23:59:59 2027 GMT
  host: smarterweather.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 10:08:20 2027 GMT
  host: developers.smarterweather.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 04:56:34 2027 GMT
  host: api.smarterweather.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: smarterweather-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for smarterweather-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: smarterweather-com
provider_slug: smarterweather-com
slug: smarterweather-com-domain-security
source_filename: smarterweather-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smarterweather.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.smarterweather.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 10:08:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smarterweather.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 04:56:34 2027 GMT\n  hsts: null\ndomains:\n- domain: smarterweather.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarterweather-com/security/smarterweather-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Weather
- Data
- Forecasting
- Climate
---

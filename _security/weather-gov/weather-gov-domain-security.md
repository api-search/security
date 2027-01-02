---
api_specs:
- filename: weather-gov-alerts-api-openapi.yml
  format: yaml
  label: Weather.gov Alerts API
  slug: weather-gov-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-alerts-api-openapi.yml
- filename: weather-gov-aviation-api-openapi.yml
  format: yaml
  label: Weather.gov Aviation API
  slug: weather-gov-aviation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-aviation-api-openapi.yml
- filename: weather-gov-glossary-api-openapi.yml
  format: yaml
  label: Weather.gov Glossary API
  slug: weather-gov-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-glossary-api-openapi.yml
- filename: weather-gov-gridpoints-api-openapi.yml
  format: yaml
  label: Weather.gov Gridpoints API
  slug: weather-gov-gridpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-gridpoints-api-openapi.yml
- filename: weather-gov-icons-api-openapi.yml
  format: yaml
  label: Weather.gov Icons API
  slug: weather-gov-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-icons-api-openapi.yml
- filename: weather-gov-offices-api-openapi.yml
  format: yaml
  label: Weather.gov Offices API
  slug: weather-gov-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-offices-api-openapi.yml
- filename: weather-gov-points-api-openapi.yml
  format: yaml
  label: Weather.gov Points API
  slug: weather-gov-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-points-api-openapi.yml
- filename: weather-gov-products-api-openapi.yml
  format: yaml
  label: Weather.gov Products API
  slug: weather-gov-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-products-api-openapi.yml
- filename: weather-gov-radar-api-openapi.yml
  format: yaml
  label: Weather.gov Radar API
  slug: weather-gov-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-radar-api-openapi.yml
- filename: weather-gov-radio-api-openapi.yml
  format: yaml
  label: Weather.gov Radio API
  slug: weather-gov-radio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-radio-api-openapi.yml
- filename: weather-gov-stations-api-openapi.yml
  format: yaml
  label: Weather.gov Stations API
  slug: weather-gov-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-stations-api-openapi.yml
- filename: weather-gov-thumbnails-api-openapi.yml
  format: yaml
  label: Weather.gov Thumbnails API
  slug: weather-gov-thumbnails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-thumbnails-api-openapi.yml
- filename: weather-gov-zones-api-openapi.yml
  format: yaml
  label: Weather.gov Zones API
  slug: weather-gov-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-gov/openapi/weather-gov-zones-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: weather.gov
  spf: false
hosts:
- cert_expires: Feb 16 10:14:18 2027 GMT
  host: www.weather.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:14:18 2027 GMT
  host: api.weather.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Weather.gov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weather.gov, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Weather.gov
provider_slug: weather-gov
slug: weather-gov-domain-security
source_filename: weather-gov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.weather.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:14:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.weather.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:14:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: weather.gov\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weather-gov/security/weather-gov-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Weather
- Government
- United States
- Forecasting
- Alerts
- Open Data
- Federal Government
- Public APIs
---

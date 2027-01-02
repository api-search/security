---
api_specs:
- filename: wunderground-forecast-api-openapi.yml
  format: yaml
  label: Weather Underground Forecast API
  slug: wunderground-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wunderground/openapi/wunderground-forecast-api-openapi.yml
- filename: wunderground-historical-api-openapi.yml
  format: yaml
  label: Weather Underground Historical API
  slug: wunderground-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wunderground/openapi/wunderground-historical-api-openapi.yml
- filename: wunderground-location-api-openapi.yml
  format: yaml
  label: Weather Underground Location API
  slug: wunderground-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wunderground/openapi/wunderground-location-api-openapi.yml
- filename: wunderground-observations-api-openapi.yml
  format: yaml
  label: Weather Underground Observations API
  slug: wunderground-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wunderground/openapi/wunderground-observations-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: wunderground.com
  spf: true
- caa:
  - 0 issue "globalsign.com"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 100 issue "letsencrypt.org"
  - 10 issue "digicert.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: weather.com
  spf: true
hosts:
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: www.wunderground.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 17 12:15:30 2027 GMT
  host: api.weather.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Weather Underground Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weather Underground, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Weather Underground
provider_slug: wunderground
slug: wunderground-domain-security
source_filename: wunderground-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wunderground.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.weather.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 12:15:30 2027 GMT\n  hsts: null\ndomains:\n- domain: wunderground.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n- domain: weather.com\n  dnssec: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 100 issue \"letsencrypt.org\"\n  - 10 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/wunderground/security/wunderground-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Weather
- Personal Weather Stations
- Hyperlocal
- Observations
- Forecast
- Historical Data
- REST API
---

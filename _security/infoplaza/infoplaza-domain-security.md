---
api_specs:
- filename: infoplaza-geo-api-openapi.yml
  format: yaml
  label: Infoplaza Geo API
  slug: infoplaza-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-geo-api-openapi.yml
- filename: infoplaza-marine-api-openapi.yml
  format: yaml
  label: Infoplaza Marine API
  slug: infoplaza-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-marine-api-openapi.yml
- filename: infoplaza-observations-api-openapi.yml
  format: yaml
  label: Infoplaza Observations API
  slug: infoplaza-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-observations-api-openapi.yml
- filename: infoplaza-port-api-openapi.yml
  format: yaml
  label: Infoplaza Port API
  slug: infoplaza-port-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-port-api-openapi.yml
- filename: infoplaza-storms-api-openapi.yml
  format: yaml
  label: Infoplaza Storms API
  slug: infoplaza-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-storms-api-openapi.yml
- filename: infoplaza-traffic-api-openapi.yml
  format: yaml
  label: Infoplaza Traffic API
  slug: infoplaza-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-traffic-api-openapi.yml
- filename: infoplaza-transit-api-openapi.yml
  format: yaml
  label: Infoplaza Transit API
  slug: infoplaza-transit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-transit-api-openapi.yml
- filename: infoplaza-weather-api-openapi.yml
  format: yaml
  label: Infoplaza Weather API
  slug: infoplaza-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-weather-api-openapi.yml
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
  domain: infoplaza.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  9 23:01:18 2027 GMT
  host: www.infoplaza.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 12:46:14 2027 GMT
  host: platform.infoplaza.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 12:22:25 2027 GMT
  host: api.infoplaza.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Infoplaza Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infoplaza, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Infoplaza
provider_slug: infoplaza
slug: infoplaza-domain-security
source_filename: infoplaza-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infoplaza.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:01:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.infoplaza.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:46:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.infoplaza.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:22:25 2027 GMT\n  hsts: null\ndomains:\n- domain: infoplaza.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infoplaza/security/infoplaza-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Weather
- Mobility
- Forecasting
- Event Planning
- Data Analytics
- Weather Data
- Marine
- Meteorology
- Geospatial
---

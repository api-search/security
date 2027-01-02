---
api_specs:
- filename: searoutes-co2-emissions-api-openapi.yml
  format: yaml
  label: Searoutes CO2 Emissions API
  slug: searoutes-co2-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searoutes/openapi/searoutes-co2-emissions-api-openapi.yml
- filename: searoutes-geocoding-api-openapi.yml
  format: yaml
  label: Searoutes Geocoding API
  slug: searoutes-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searoutes/openapi/searoutes-geocoding-api-openapi.yml
- filename: searoutes-ocean-routing-api-openapi.yml
  format: yaml
  label: Searoutes Ocean Routing API
  slug: searoutes-ocean-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searoutes/openapi/searoutes-ocean-routing-api-openapi.yml
- filename: searoutes-search-api-openapi.yml
  format: yaml
  label: Searoutes Search API
  slug: searoutes-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searoutes/openapi/searoutes-search-api-openapi.yml
- filename: searoutes-vessel-api-openapi.yml
  format: yaml
  label: Searoutes Vessel API
  slug: searoutes-vessel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searoutes/openapi/searoutes-vessel-api-openapi.yml
- filename: searoutes-weather-api-openapi.yml
  format: yaml
  label: Searoutes Weather API
  slug: searoutes-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searoutes/openapi/searoutes-weather-api-openapi.yml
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
  domain: searoutes.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar 16 08:47:10 2027 GMT
  host: searoutes.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 14:33:16 2027 GMT
  host: developer.searoutes.com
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
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.searoutes.com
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
name: Searoutes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Searoutes, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Searoutes
provider_slug: searoutes
slug: searoutes-domain-security
source_filename: searoutes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: searoutes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:47:10 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.searoutes.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:33:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.searoutes.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: searoutes.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searoutes/security/searoutes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Maritime
- Sea Routing
- Ocean Freight
- CO2 Emissions
- Carbon Accounting
- Vessel Tracking
- AIS
- Geocoding
- Logistics
- Supply Chain
---

---
api_specs:
- filename: weatherofrecord-com-forecast-api-openapi.yml
  format: yaml
  label: Weather of Record Forecast API
  slug: weatherofrecord-com-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-forecast-api-openapi.yml
- filename: weatherofrecord-com-keys-api-openapi.yml
  format: yaml
  label: Weather of Record Keys API
  slug: weatherofrecord-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-keys-api-openapi.yml
- filename: weatherofrecord-com-lookups-api-openapi.yml
  format: yaml
  label: Weather of Record Lookups API
  slug: weatherofrecord-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-lookups-api-openapi.yml
- filename: weatherofrecord-com-openapi-json-api-openapi.yml
  format: yaml
  label: Weather of Record Openapi.json API
  slug: weatherofrecord-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-openapi-json-api-openapi.yml
- filename: weatherofrecord-com-storms-api-openapi.yml
  format: yaml
  label: Weather of Record Storms API
  slug: weatherofrecord-com-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-storms-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: weatherofrecord.com
  spf: true
hosts:
- cert_expires: Feb  5 07:35:22 2027 GMT
  host: weatherofrecord.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weather of Record Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weather of Record, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Weather of Record
provider_slug: weatherofrecord-com
slug: weatherofrecord-com-domain-security
source_filename: weatherofrecord-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weatherofrecord.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:35:22 2027 GMT\n  hsts: false\ndomains:\n- domain: weatherofrecord.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weatherofrecord-com/security/weatherofrecord-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Weather
- Records
- Data
- Insurance
---

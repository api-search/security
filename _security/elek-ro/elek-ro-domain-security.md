---
api_specs:
- filename: elek-ro-companies-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Companies API
  slug: elek-ro-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-companies-api-openapi.yml
- filename: elek-ro-comparison-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Comparison API
  slug: elek-ro-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-comparison-api-openapi.yml
- filename: elek-ro-county-pages-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) County Pages API
  slug: elek-ro-county-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-county-pages-api-openapi.yml
- filename: elek-ro-coverage-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Coverage API
  slug: elek-ro-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-coverage-api-openapi.yml
- filename: elek-ro-ev-rates-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Ev Rates API
  slug: elek-ro-ev-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-ev-rates-api-openapi.yml
- filename: elek-ro-guides-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Guides API
  slug: elek-ro-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-guides-api-openapi.yml
- filename: elek-ro-locations-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Locations API
  slug: elek-ro-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-locations-api-openapi.yml
- filename: elek-ro-prosumers-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Prosumers API
  slug: elek-ro-prosumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-prosumers-api-openapi.yml
- filename: elek-ro-prosumers-json-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Prosumers.json API
  slug: elek-ro-prosumers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-prosumers-json-api-openapi.yml
- filename: elek-ro-recommendations-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Recommendations API
  slug: elek-ro-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-recommendations-api-openapi.yml
- filename: elek-ro-services-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Services API
  slug: elek-ro-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-services-api-openapi.yml
- filename: elek-ro-stations-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Stations API
  slug: elek-ro-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-stations-api-openapi.yml
- filename: elek-ro-stations-geojson-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Stations.geojson API
  slug: elek-ro-stations-geojson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-stations-geojson-api-openapi.yml
- filename: elek-ro-suppliers-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Suppliers API
  slug: elek-ro-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-suppliers-api-openapi.yml
- filename: elek-ro-tariffs-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Tariffs API
  slug: elek-ro-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-tariffs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elek.ro
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 12:09:17 2027 GMT
  host: www.elek.ro
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elek (LIMIT SRL) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elek (LIMIT SRL), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elek (LIMIT SRL)
provider_slug: elek-ro
slug: elek-ro-domain-security
source_filename: elek-ro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elek.ro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:09:17 2027 GMT\n  hsts: false\ndomains:\n- domain: elek.ro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elek-ro/security/elek-ro-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Energy
- Open Data
- Romania
- Electricity
- EV Charging
---

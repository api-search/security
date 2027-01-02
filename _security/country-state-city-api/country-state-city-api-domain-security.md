---
api_specs:
- filename: country-state-city-api-cities-api-openapi.yml
  format: yaml
  label: Country State City API Cities API
  slug: country-state-city-api-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/country-state-city-api/openapi/country-state-city-api-cities-api-openapi.yml
- filename: country-state-city-api-countries-api-openapi.yml
  format: yaml
  label: Country State City API Countries API
  slug: country-state-city-api-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/country-state-city-api/openapi/country-state-city-api-countries-api-openapi.yml
- filename: country-state-city-api-states-api-openapi.yml
  format: yaml
  label: Country State City API States API
  slug: country-state-city-api-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/country-state-city-api/openapi/country-state-city-api-states-api-openapi.yml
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
  domain: countrystatecity.in
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 17:14:36 2027 GMT
  host: countrystatecity.in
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
- cert_expires: Feb  6 17:14:36 2027 GMT
  host: docs.countrystatecity.in
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  6 17:14:36 2027 GMT
  host: api.countrystatecity.in
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Country State City API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Country State City API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Country State City API
provider_slug: country-state-city-api
slug: country-state-city-api-domain-security
source_filename: country-state-city-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: countrystatecity.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:14:36 2027 GMT\n  hsts: false\n- host: docs.countrystatecity.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:14:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.countrystatecity.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:14:36 2027 GMT\n  hsts: null\ndomains:\n- domain: countrystatecity.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/country-state-city-api/security/country-state-city-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Capital
- Cities
- Countries
- Currency
- Geography
- Geolocation
- ISO 3166
- JSON
- Phone Codes
- Provinces
- Reference Data
- Regions
- States
- Timezone
---

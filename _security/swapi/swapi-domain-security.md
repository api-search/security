---
api_specs:
- filename: swapi-films-api-openapi.yml
  format: yaml
  label: SWAPI - Star Wars API Films API
  slug: swapi-films-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapi/openapi/swapi-films-api-openapi.yml
- filename: swapi-people-api-openapi.yml
  format: yaml
  label: SWAPI - Star Wars API People API
  slug: swapi-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapi/openapi/swapi-people-api-openapi.yml
- filename: swapi-planets-api-openapi.yml
  format: yaml
  label: SWAPI - Star Wars API Planets API
  slug: swapi-planets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapi/openapi/swapi-planets-api-openapi.yml
- filename: swapi-species-api-openapi.yml
  format: yaml
  label: SWAPI - Star Wars API Species API
  slug: swapi-species-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapi/openapi/swapi-species-api-openapi.yml
- filename: swapi-starships-api-openapi.yml
  format: yaml
  label: SWAPI - Star Wars API Starships API
  slug: swapi-starships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapi/openapi/swapi-starships-api-openapi.yml
- filename: swapi-vehicles-api-openapi.yml
  format: yaml
  label: SWAPI - Star Wars API Vehicles API
  slug: swapi-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapi/openapi/swapi-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swapi.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swapi.tech
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 15 01:02:42 2027 GMT
  host: swapi.dev
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 11:48:54 2027 GMT
  host: www.swapi.tech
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SWAPI - Star Wars API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SWAPI - Star Wars API, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SWAPI - Star Wars API
provider_slug: swapi
slug: swapi-domain-security
source_filename: swapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swapi.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 01:02:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: www.swapi.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:48:54 2027 GMT\n  hsts: null\ndomains:\n- domain: swapi.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: swapi.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swapi/security/swapi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Star Wars
- Open Source
- Teaching API
- Public APIs
- REST
- GraphQL
- Entertainment
- Datasets
---

---
api_specs:
- filename: star-wars-films-api-openapi.yml
  format: yaml
  label: Star Wars API Films API
  slug: star-wars-films-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star-wars/openapi/star-wars-films-api-openapi.yml
- filename: star-wars-people-api-openapi.yml
  format: yaml
  label: Star Wars API People API
  slug: star-wars-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star-wars/openapi/star-wars-people-api-openapi.yml
- filename: star-wars-planets-api-openapi.yml
  format: yaml
  label: Star Wars API Planets API
  slug: star-wars-planets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star-wars/openapi/star-wars-planets-api-openapi.yml
- filename: star-wars-species-api-openapi.yml
  format: yaml
  label: Star Wars API Species API
  slug: star-wars-species-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star-wars/openapi/star-wars-species-api-openapi.yml
- filename: star-wars-starships-api-openapi.yml
  format: yaml
  label: Star Wars API Starships API
  slug: star-wars-starships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star-wars/openapi/star-wars-starships-api-openapi.yml
- filename: star-wars-vehicles-api-openapi.yml
  format: yaml
  label: Star Wars API Vehicles API
  slug: star-wars-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star-wars/openapi/star-wars-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: swapi.info
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 20:05:13 2027 GMT
  host: swapi.info
  hsts: true
  hsts_max_age: 31536000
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
name: Star Wars API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Star Wars API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Star Wars API
provider_slug: star-wars
slug: star-wars-domain-security
source_filename: star-wars-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swapi.info\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:05:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swapi.info\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/star-wars/security/star-wars-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Star Wars
- Science Fiction
- Entertainment
- Film
- Characters
- Planets
- Starships
- Species
- Open Source
---

---
api_specs:
- filename: game-of-thrones-books-api-openapi.yml
  format: yaml
  label: An API of Ice and Fire Books API
  slug: game-of-thrones-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/game-of-thrones/openapi/game-of-thrones-books-api-openapi.yml
- filename: game-of-thrones-characters-api-openapi.yml
  format: yaml
  label: An API of Ice and Fire Characters API
  slug: game-of-thrones-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/game-of-thrones/openapi/game-of-thrones-characters-api-openapi.yml
- filename: game-of-thrones-houses-api-openapi.yml
  format: yaml
  label: An API of Ice and Fire Houses API
  slug: game-of-thrones-houses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/game-of-thrones/openapi/game-of-thrones-houses-api-openapi.yml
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
  domain: anapioficeandfire.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 14:07:55 2027 GMT
  host: anapioficeandfire.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 24 14:07:55 2027 GMT
  host: www.anapioficeandfire.com
  hsts: true
  hsts_max_age: 2592000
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
name: An API of Ice and Fire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for An API of Ice and Fire, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: An API of Ice and Fire
provider_slug: game-of-thrones
slug: game-of-thrones-domain-security
source_filename: game-of-thrones-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anapioficeandfire.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:07:55 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.anapioficeandfire.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:07:55 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: anapioficeandfire.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/game-of-thrones/security/game-of-thrones-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Game of Thrones
- ASOIAF
- Books
- Characters
- Houses
- Fantasy
- Entertainment
- OpenAPI
---

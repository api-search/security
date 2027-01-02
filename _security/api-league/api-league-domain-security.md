---
api_specs:
- filename: api-league-art-api-openapi.yml
  format: yaml
  label: API League Art API
  slug: api-league-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-art-api-openapi.yml
- filename: api-league-books-api-openapi.yml
  format: yaml
  label: API League Books API
  slug: api-league-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-books-api-openapi.yml
- filename: api-league-food-api-openapi.yml
  format: yaml
  label: API League Food API
  slug: api-league-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-food-api-openapi.yml
- filename: api-league-games-api-openapi.yml
  format: yaml
  label: API League Games API
  slug: api-league-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-games-api-openapi.yml
- filename: api-league-humor-api-openapi.yml
  format: yaml
  label: API League Humor API
  slug: api-league-humor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-humor-api-openapi.yml
- filename: api-league-knowledge-api-openapi.yml
  format: yaml
  label: API League Knowledge API
  slug: api-league-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-knowledge-api-openapi.yml
- filename: api-league-math-api-openapi.yml
  format: yaml
  label: API League Math API
  slug: api-league-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-math-api-openapi.yml
- filename: api-league-media-api-openapi.yml
  format: yaml
  label: API League Media API
  slug: api-league-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-media-api-openapi.yml
- filename: api-league-news-api-openapi.yml
  format: yaml
  label: API League News API
  slug: api-league-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-news-api-openapi.yml
- filename: api-league-storage-api-openapi.yml
  format: yaml
  label: API League Storage API
  slug: api-league-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-storage-api-openapi.yml
- filename: api-league-text-api-openapi.yml
  format: yaml
  label: API League Text API
  slug: api-league-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-text-api-openapi.yml
- filename: api-league-web-api-openapi.yml
  format: yaml
  label: API League Web API
  slug: api-league-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-league/openapi/api-league-web-api-openapi.yml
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
  domain: apileague.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 11 03:50:40 2027 GMT
  host: apileague.com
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
- cert_expires: Jan 27 12:24:52 2027 GMT
  host: api.apileague.com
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
name: API League Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API League, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: API League
provider_slug: api-league
slug: api-league-domain-security
source_filename: api-league-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apileague.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:50:40 2027 GMT\n  hsts: false\n- host: api.apileague.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:24:52 2027 GMT\n  hsts: null\ndomains:\n- domain: apileague.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api-league/security/api-league-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Marketplace
- Books
- Developer Tools
- Food
- Humor
- News
- SDK
- Text Processing
---

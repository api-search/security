---
api_specs:
- filename: new-york-times-company-archive-api-openapi.yml
  format: yaml
  label: The New York Times Company Archive API
  slug: new-york-times-company-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-archive-api-openapi.yml
- filename: new-york-times-company-content-api-openapi.yml
  format: yaml
  label: The New York Times Company Content API
  slug: new-york-times-company-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-content-api-openapi.yml
- filename: new-york-times-company-content-json-api-openapi.yml
  format: yaml
  label: The New York Times Company Content.json API
  slug: new-york-times-company-content-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-content-json-api-openapi.yml
- filename: new-york-times-company-events-api-openapi.yml
  format: yaml
  label: The New York Times Company Events API
  slug: new-york-times-company-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-events-api-openapi.yml
- filename: new-york-times-company-lists-api-openapi.yml
  format: yaml
  label: The New York Times Company Lists API
  slug: new-york-times-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-lists-api-openapi.yml
- filename: new-york-times-company-lists-json-api-openapi.yml
  format: yaml
  label: The New York Times Company Lists.json API
  slug: new-york-times-company-lists-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-lists-json-api-openapi.yml
- filename: new-york-times-company-most-popular-api-openapi.yml
  format: yaml
  label: The New York Times Company Most Popular API
  slug: new-york-times-company-most-popular-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-most-popular-api-openapi.yml
- filename: new-york-times-company-movies-api-openapi.yml
  format: yaml
  label: The New York Times Company Movies API
  slug: new-york-times-company-movies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-movies-api-openapi.yml
- filename: new-york-times-company-name-api-openapi.yml
  format: yaml
  label: The New York Times Company Name API
  slug: new-york-times-company-name-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-name-api-openapi.yml
- filename: new-york-times-company-reviews-json-api-openapi.yml
  format: yaml
  label: The New York Times Company Reviews.json API
  slug: new-york-times-company-reviews-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-reviews-json-api-openapi.yml
- filename: new-york-times-company-search-api-openapi.yml
  format: yaml
  label: The New York Times Company Search API
  slug: new-york-times-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-search-api-openapi.yml
- filename: new-york-times-company-search-json-api-openapi.yml
  format: yaml
  label: The New York Times Company Search.json API
  slug: new-york-times-company-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-search-json-api-openapi.yml
- filename: new-york-times-company-stories-api-openapi.yml
  format: yaml
  label: The New York Times Company Stories API
  slug: new-york-times-company-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-stories-api-openapi.yml
- filename: new-york-times-company-timestags-api-openapi.yml
  format: yaml
  label: The New York Times Company Timestags API
  slug: new-york-times-company-timestags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-timestags-api-openapi.yml
- filename: new-york-times-company-user-content-api-openapi.yml
  format: yaml
  label: The New York Times Company User Content API
  slug: new-york-times-company-user-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-york-times-company/openapi/new-york-times-company-user-content-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "certainly.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: nytimes.com
  spf: true
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: nytimes.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 07:32:58 2027 GMT
  host: developer.nytimes.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 07:44:18 2027 GMT
  host: api.nytimes.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The New York Times Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The New York Times Company, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The New York Times Company
provider_slug: new-york-times-company
slug: new-york-times-company-domain-security
source_filename: new-york-times-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nytimes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.nytimes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:32:58 2027 GMT\n  hsts: null\n- host: api.nytimes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:44:18 2027 GMT\n  hsts: null\ndomains:\n- domain: nytimes.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/new-york-times-company/security/new-york-times-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Media
- Publishing
- Newspapers
- Articles
- Books
- Movies
- Sports
- Games
- Cooking
- Reviews
- Search
- Semantic
- Tagging
- Controlled Vocabulary
- Geographic
- Archives
- Journalism
---

---
api_specs:
- filename: the-open-movie-database-search-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search API
  slug: the-open-movie-database-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-api-openapi.yml
- filename: the-open-movie-database-search-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search Parameter API
  slug: the-open-movie-database-search-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-parameter-api-openapi.yml
- filename: the-open-movie-database-title-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Title Parameter API
  slug: the-open-movie-database-title-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-title-parameter-api-openapi.yml
- filename: the-open-movie-database-id-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database ID Parameter API
  slug: the-open-movie-database-id-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-id-parameter-api-openapi.yml
- filename: the-open-movie-database-movies-api-openapi.yml
  format: yaml
  label: The Open Movie Database Movies API
  slug: the-open-movie-database-movies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-movies-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: omdbapi.com
  spf: true
hosts:
- cert_expires: Feb 17 16:31:10 2027 GMT
  host: www.omdbapi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 17 16:31:10 2027 GMT
  host: omdbapi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 17 16:31:10 2027 GMT
  host: img.omdbapi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Open Movie Database Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Open Movie Database, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Open Movie Database
provider_slug: the-open-movie-database
slug: the-open-movie-database-domain-security
source_filename: the-open-movie-database-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.omdbapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:31:10 2027 GMT\n  hsts: false\n- host: omdbapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:31:10 2027 GMT\n  hsts: false\n- host: img.omdbapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:31:10 2027 GMT\n  hsts: false\ndomains:\n- domain: omdbapi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-open-movie-database/security/the-open-movie-database-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Entertainment
- Movies
- Television
- IMDb
- Metadata
- Video
- Public APIs
- Ratings
- Posters
- Open Data
---

---
api_specs:
- filename: tmdb-account-api-openapi.yml
  format: yaml
  label: The Movie Database Account API
  slug: tmdb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-account-api-openapi.yml
- filename: tmdb-authentication-api-openapi.yml
  format: yaml
  label: The Movie Database Authentication API
  slug: tmdb-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-authentication-api-openapi.yml
- filename: tmdb-certification-api-openapi.yml
  format: yaml
  label: The Movie Database Certification API
  slug: tmdb-certification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-certification-api-openapi.yml
- filename: tmdb-collection-api-openapi.yml
  format: yaml
  label: The Movie Database Collection API
  slug: tmdb-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-collection-api-openapi.yml
- filename: tmdb-company-api-openapi.yml
  format: yaml
  label: The Movie Database Company API
  slug: tmdb-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-company-api-openapi.yml
- filename: tmdb-configuration-api-openapi.yml
  format: yaml
  label: The Movie Database Configuration API
  slug: tmdb-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-configuration-api-openapi.yml
- filename: tmdb-credit-api-openapi.yml
  format: yaml
  label: The Movie Database Credit API
  slug: tmdb-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-credit-api-openapi.yml
- filename: tmdb-discover-api-openapi.yml
  format: yaml
  label: The Movie Database Discover API
  slug: tmdb-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-discover-api-openapi.yml
- filename: tmdb-find-api-openapi.yml
  format: yaml
  label: The Movie Database Find API
  slug: tmdb-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-find-api-openapi.yml
- filename: tmdb-genre-api-openapi.yml
  format: yaml
  label: The Movie Database Genre API
  slug: tmdb-genre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-genre-api-openapi.yml
- filename: tmdb-guest-session-api-openapi.yml
  format: yaml
  label: The Movie Database Guest Session API
  slug: tmdb-guest-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-guest-session-api-openapi.yml
- filename: tmdb-keyword-api-openapi.yml
  format: yaml
  label: The Movie Database Keyword API
  slug: tmdb-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-keyword-api-openapi.yml
- filename: tmdb-list-api-openapi.yml
  format: yaml
  label: The Movie Database List API
  slug: tmdb-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-list-api-openapi.yml
- filename: tmdb-movie-api-openapi.yml
  format: yaml
  label: The Movie Database Movie API
  slug: tmdb-movie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-movie-api-openapi.yml
- filename: tmdb-network-api-openapi.yml
  format: yaml
  label: The Movie Database Network API
  slug: tmdb-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-network-api-openapi.yml
- filename: tmdb-person-api-openapi.yml
  format: yaml
  label: The Movie Database Person API
  slug: tmdb-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-person-api-openapi.yml
- filename: tmdb-review-api-openapi.yml
  format: yaml
  label: The Movie Database Review API
  slug: tmdb-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-review-api-openapi.yml
- filename: tmdb-search-api-openapi.yml
  format: yaml
  label: The Movie Database Search API
  slug: tmdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-search-api-openapi.yml
- filename: tmdb-trending-api-openapi.yml
  format: yaml
  label: The Movie Database Trending API
  slug: tmdb-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-trending-api-openapi.yml
- filename: tmdb-tv-api-openapi.yml
  format: yaml
  label: The Movie Database Tv API
  slug: tmdb-tv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-tv-api-openapi.yml
- filename: tmdb-watch-api-openapi.yml
  format: yaml
  label: The Movie Database Watch API
  slug: tmdb-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-watch-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: themoviedb.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: www.themoviedb.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 06:13:06 2027 GMT
  host: developer.themoviedb.org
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
- cert_expires: May  4 23:59:59 2027 GMT
  host: api.themoviedb.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Movie Database (TMDB) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Movie Database (TMDB), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: The Movie Database (TMDB)
provider_slug: tmdb
slug: tmdb-domain-security
source_filename: tmdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.themoviedb.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.themoviedb.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:13:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.themoviedb.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: themoviedb.org\n  dnssec: true\n  dnssec_validated: true\n\
  \  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tmdb/security/tmdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Catalog
- Discovery
- Entertainment
- Image
- Media
- Metadata
- Movies
- People
- Recommendations
- Reviews
- Search
- Streaming
- Trending
- TV
- Video
- Watch Providers
---

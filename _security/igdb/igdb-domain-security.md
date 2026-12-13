---
api_specs:
- filename: igdb-companies-api-openapi.yml
  format: yaml
  label: IGDB Companies API
  slug: igdb-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-companies-api-openapi.yml
- filename: igdb-games-api-openapi.yml
  format: yaml
  label: IGDB Games API
  slug: igdb-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-games-api-openapi.yml
- filename: igdb-genres-api-openapi.yml
  format: yaml
  label: IGDB Genres API
  slug: igdb-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-genres-api-openapi.yml
- filename: igdb-media-api-openapi.yml
  format: yaml
  label: IGDB Media API
  slug: igdb-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-media-api-openapi.yml
- filename: igdb-platforms-api-openapi.yml
  format: yaml
  label: IGDB Platforms API
  slug: igdb-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-platforms-api-openapi.yml
- filename: igdb-reference-api-openapi.yml
  format: yaml
  label: IGDB Reference API
  slug: igdb-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-reference-api-openapi.yml
- filename: igdb-releases-api-openapi.yml
  format: yaml
  label: IGDB Releases API
  slug: igdb-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-releases-api-openapi.yml
- filename: igdb-search-api-openapi.yml
  format: yaml
  label: IGDB Search API
  slug: igdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igdb/openapi/igdb-search-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: igdb.com
  spf: true
hosts:
- cert_expires: Jan 17 14:04:06 2027 GMT
  host: www.igdb.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: api.igdb.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: IGDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IGDB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IGDB
provider_slug: igdb
slug: igdb-domain-security
source_filename: igdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.igdb.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:04:06 2027 GMT\n  hsts: null\n- host: api.igdb.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: igdb.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/igdb/security/igdb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Entertainment
- Game Database
- Gaming
- Video Games
- Genres
- Release Data
---

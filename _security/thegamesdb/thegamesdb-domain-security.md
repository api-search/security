---
api_specs:
- filename: thegamesdb-developers-api-openapi.yml
  format: yaml
  label: TheGamesDB Developers API
  slug: thegamesdb-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-developers-api-openapi.yml
- filename: thegamesdb-games-api-openapi.yml
  format: yaml
  label: TheGamesDB Games API
  slug: thegamesdb-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-games-api-openapi.yml
- filename: thegamesdb-genres-api-openapi.yml
  format: yaml
  label: TheGamesDB Genres API
  slug: thegamesdb-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-genres-api-openapi.yml
- filename: thegamesdb-platforms-api-openapi.yml
  format: yaml
  label: TheGamesDB Platforms API
  slug: thegamesdb-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-platforms-api-openapi.yml
- filename: thegamesdb-publishers-api-openapi.yml
  format: yaml
  label: TheGamesDB Publishers API
  slug: thegamesdb-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-publishers-api-openapi.yml
- filename: thegamesdb-countries-api-openapi.yml
  format: yaml
  label: TheGamesDB Countries API
  slug: thegamesdb-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-countries-api-openapi.yml
- filename: thegamesdb-regions-api-openapi.yml
  format: yaml
  label: TheGamesDB Regions API
  slug: thegamesdb-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-regions-api-openapi.yml
- filename: thegamesdb-utility-api-openapi.yml
  format: yaml
  label: TheGamesDB Utility API
  slug: thegamesdb-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-utility-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: thegamesdb.net
  spf: true
hosts:
- cert_expires: Feb 19 14:15:30 2027 GMT
  host: thegamesdb.net
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 13 15:15:29 2027 GMT
  host: api.thegamesdb.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TheGamesDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheGamesDB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TheGamesDB
provider_slug: thegamesdb
slug: thegamesdb-domain-security
source_filename: thegamesdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thegamesdb.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:15:30 2027 GMT\n  hsts: false\n- host: api.thegamesdb.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 15:15:29 2027 GMT\n  hsts: false\ndomains:\n- domain: thegamesdb.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thegamesdb/security/thegamesdb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Database
- Gaming
- Video Games
- Metadata
- Artwork
---

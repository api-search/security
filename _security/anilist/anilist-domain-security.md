---
api_specs:
- filename: anilist-oauth2-api-openapi.yml
  format: yaml
  label: AniList O Auth2 API
  slug: anilist-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anilist/openapi/anilist-oauth2-api-openapi.yml
- filename: anilist-graph-ql-api-openapi.yml
  format: yaml
  label: AniList Graph QL API
  slug: anilist-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anilist/openapi/anilist-graph-ql-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: anilist.co
  spf: true
hosts:
- cert_expires: Feb  3 19:43:14 2027 GMT
  host: anilist.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  8 14:03:48 2027 GMT
  host: docs.anilist.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 19:43:14 2027 GMT
  host: graphql.anilist.co
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AniList Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AniList, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AniList
provider_slug: anilist
slug: anilist-domain-security
source_filename: anilist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anilist.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:43:14 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.anilist.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 14:03:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: graphql.anilist.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:43:14 2027 GMT\n  hsts: null\ndomains:\n- domain: anilist.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anilist/security/anilist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Anime
- Manga
- Entertainment
- Media
- Social
- Database
- GraphQL
- OAuth
- Public APIs
- Authentication
---

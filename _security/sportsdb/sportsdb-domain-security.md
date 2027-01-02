---
api_specs:
- filename: sportsdb-events-api-openapi.yml
  format: yaml
  label: TheSportsDB Events API
  slug: sportsdb-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-events-api-openapi.yml
- filename: sportsdb-leagues-api-openapi.yml
  format: yaml
  label: TheSportsDB Leagues API
  slug: sportsdb-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-leagues-api-openapi.yml
- filename: sportsdb-livescores-api-openapi.yml
  format: yaml
  label: TheSportsDB Livescores API
  slug: sportsdb-livescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-livescores-api-openapi.yml
- filename: sportsdb-lookup-api-openapi.yml
  format: yaml
  label: TheSportsDB Lookup API
  slug: sportsdb-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-lookup-api-openapi.yml
- filename: sportsdb-players-api-openapi.yml
  format: yaml
  label: TheSportsDB Players API
  slug: sportsdb-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-players-api-openapi.yml
- filename: sportsdb-search-api-openapi.yml
  format: yaml
  label: TheSportsDB Search API
  slug: sportsdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-search-api-openapi.yml
- filename: sportsdb-teams-api-openapi.yml
  format: yaml
  label: TheSportsDB Teams API
  slug: sportsdb-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-teams-api-openapi.yml
- filename: sportsdb-lists-api-openapi.yml
  format: yaml
  label: TheSportsDB Lists API
  slug: sportsdb-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-lists-api-openapi.yml
- filename: sportsdb-seasons-api-openapi.yml
  format: yaml
  label: TheSportsDB Seasons API
  slug: sportsdb-seasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-seasons-api-openapi.yml
- filename: sportsdb-v2-api-all-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API All API
  slug: sportsdb-v2-api-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-all-api-openapi.yml
- filename: sportsdb-v2-api-filter-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Filter API
  slug: sportsdb-v2-api-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-filter-api-openapi.yml
- filename: sportsdb-v2-api-list-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API List API
  slug: sportsdb-v2-api-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-list-api-openapi.yml
- filename: sportsdb-v2-api-livescores-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Livescores API
  slug: sportsdb-v2-api-livescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-livescores-api-openapi.yml
- filename: sportsdb-v2-api-lookup-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Lookup API
  slug: sportsdb-v2-api-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-lookup-api-openapi.yml
- filename: sportsdb-v2-api-schedule-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Schedule API
  slug: sportsdb-v2-api-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-schedule-api-openapi.yml
- filename: sportsdb-v2-api-search-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Search API
  slug: sportsdb-v2-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thesportsdb.com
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
- cert_expires: Feb 14 18:20:10 2027 GMT
  host: www.thesportsdb.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TheSportsDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheSportsDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TheSportsDB
provider_slug: sportsdb
slug: sportsdb-domain-security
source_filename: sportsdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thesportsdb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:20:10 2027 GMT\n  hsts: false\ndomains:\n- domain: thesportsdb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sportsdb/security/sportsdb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports
- Sports Data
- Team
- Player
- Event
---

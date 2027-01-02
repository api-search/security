---
api_specs:
- filename: instantdb-asyncapi.yml
  format: yaml
  label: InstantDB Realtime Sync API
  slug: instantdb-realtime-sync-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/instantdb/asyncapi/instantdb-asyncapi.yml
- filename: instantdb-auth-api-openapi.yml
  format: yaml
  label: InstantDB Auth API
  slug: instantdb-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instantdb/openapi/instantdb-auth-api-openapi.yml
- filename: instantdb-presence-api-openapi.yml
  format: yaml
  label: InstantDB Presence API
  slug: instantdb-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instantdb/openapi/instantdb-presence-api-openapi.yml
- filename: instantdb-query-api-openapi.yml
  format: yaml
  label: InstantDB Query API
  slug: instantdb-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instantdb/openapi/instantdb-query-api-openapi.yml
- filename: instantdb-storage-api-openapi.yml
  format: yaml
  label: InstantDB Storage API
  slug: instantdb-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instantdb/openapi/instantdb-storage-api-openapi.yml
- filename: instantdb-transactions-api-openapi.yml
  format: yaml
  label: InstantDB Transactions API
  slug: instantdb-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instantdb/openapi/instantdb-transactions-api-openapi.yml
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
  domain: instantdb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 21:31:31 2027 GMT
  host: www.instantdb.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.instantdb.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: InstantDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InstantDB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: InstantDB
provider_slug: instantdb
slug: instantdb-domain-security
source_filename: instantdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.instantdb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:31:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.instantdb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: instantdb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instantdb/security/instantdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Real-Time
- Sync
- Backend
- Local-First
---

---
api_specs:
- filename: questdb-chk-api-openapi.yml
  format: yaml
  label: QuestDB Chk API
  slug: questdb-chk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/questdb/openapi/questdb-chk-api-openapi.yml
- filename: questdb-exec-api-openapi.yml
  format: yaml
  label: QuestDB Exec API
  slug: questdb-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/questdb/openapi/questdb-exec-api-openapi.yml
- filename: questdb-exp-api-openapi.yml
  format: yaml
  label: QuestDB Exp API
  slug: questdb-exp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/questdb/openapi/questdb-exp-api-openapi.yml
- filename: questdb-imp-api-openapi.yml
  format: yaml
  label: QuestDB Imp API
  slug: questdb-imp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/questdb/openapi/questdb-imp-api-openapi.yml
- filename: questdb-settings-api-openapi.yml
  format: yaml
  label: QuestDB Settings API
  slug: questdb-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/questdb/openapi/questdb-settings-api-openapi.yml
- filename: questdb-write-api-openapi.yml
  format: yaml
  label: QuestDB Write API
  slug: questdb-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/questdb/openapi/questdb-write-api-openapi.yml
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
  domain: questdb.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 03:53:47 2027 GMT
  host: questdb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QuestDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuestDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: QuestDB
provider_slug: questdb
slug: questdb-domain-security
source_filename: questdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: questdb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:53:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: questdb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/questdb/security/questdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Time Series
- SQL
- Open Source
- Performance
- ILP
- PostgreSQL
---

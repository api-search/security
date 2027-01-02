---
api_specs:
- filename: kvdb-buckets-api-openapi.yml
  format: yaml
  label: KVdb Buckets API
  slug: kvdb-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvdb/openapi/kvdb-buckets-api-openapi.yml
- filename: kvdb-keys-api-openapi.yml
  format: yaml
  label: KVdb Keys API
  slug: kvdb-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvdb/openapi/kvdb-keys-api-openapi.yml
- filename: kvdb-scripts-api-openapi.yml
  format: yaml
  label: KVdb Scripts API
  slug: kvdb-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvdb/openapi/kvdb-scripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kvdb.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 11:42:18 2027 GMT
  host: kvdb.io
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
name: KVdb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KVdb, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: KVdb
provider_slug: kvdb
slug: kvdb-domain-security
source_filename: kvdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kvdb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 11:42:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kvdb.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kvdb/security/kvdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Key-Value Store
- NoSQL
- Serverless
---

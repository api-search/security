---
api_specs:
- filename: paradedb-openapi-json-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud API - Specification
  slug: paradedb-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-openapi-json-api-openapi.yml
- filename: paradedb-openapi-yaml-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud API - Specification (YAML)
  slug: paradedb-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-openapi-yaml-api-openapi.yml
- filename: paradedb-organizations-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud Organizations API
  slug: paradedb-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-organizations-api-openapi.yml
- filename: paradedb-whoami-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud Whoami API
  slug: paradedb-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-whoami-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paradedb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - slack
  - stripe
hosts:
- cert_expires: Feb 15 07:43:34 2027 GMT
  host: www.paradedb.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 18:35:35 2027 GMT
  host: api.paradedb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ParadeDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ParadeDB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ParadeDB
provider_slug: paradedb
slug: paradedb-domain-security
source_filename: paradedb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paradedb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:43:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.paradedb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 18:35:35 2027 GMT\n  hsts: null\ndomains:\n- domain: paradedb.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paradedb/security/paradedb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Full-Text Search
- Vector Search
- Analytics
- PostgreSQL
- Database
- Elasticsearch Alternative
- Cloud
---

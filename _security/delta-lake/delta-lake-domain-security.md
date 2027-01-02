---
api_specs:
- filename: delta-lake-schemas-api-openapi.yml
  format: yaml
  label: Delta Lake Schemas API
  slug: delta-lake-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-lake/openapi/delta-lake-schemas-api-openapi.yml
- filename: delta-lake-shares-api-openapi.yml
  format: yaml
  label: Delta Lake Shares API
  slug: delta-lake-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-lake/openapi/delta-lake-shares-api-openapi.yml
- filename: delta-lake-tables-api-openapi.yml
  format: yaml
  label: Delta Lake Tables API
  slug: delta-lake-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-lake/openapi/delta-lake-tables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: delta.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 10:36:29 2027 GMT
  host: delta.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 10:36:29 2027 GMT
  host: docs.delta.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: sharing.delta.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Delta Lake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delta Lake, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Delta Lake
provider_slug: delta-lake
slug: delta-lake-domain-security
source_filename: delta-lake-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: delta.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.delta.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sharing.delta.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: delta.io\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delta-lake/security/delta-lake-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data
- Data Lake
- Lakehouse
- Linux Foundation
- Open Source
- Storage
- Streaming
---

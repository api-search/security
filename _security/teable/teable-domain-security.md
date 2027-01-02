---
api_specs:
- filename: teable-attachment-api-openapi.yml
  format: yaml
  label: Teable Attachment API
  slug: teable-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teable/openapi/teable-attachment-api-openapi.yml
- filename: teable-base-api-openapi.yml
  format: yaml
  label: Teable Base API
  slug: teable-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teable/openapi/teable-base-api-openapi.yml
- filename: teable-field-api-openapi.yml
  format: yaml
  label: Teable Field API
  slug: teable-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teable/openapi/teable-field-api-openapi.yml
- filename: teable-record-api-openapi.yml
  format: yaml
  label: Teable Record API
  slug: teable-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teable/openapi/teable-record-api-openapi.yml
- filename: teable-space-api-openapi.yml
  format: yaml
  label: Teable Space API
  slug: teable-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teable/openapi/teable-space-api-openapi.yml
- filename: teable-table-api-openapi.yml
  format: yaml
  label: Teable Table API
  slug: teable-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teable/openapi/teable-table-api-openapi.yml
- filename: teable-view-api-openapi.yml
  format: yaml
  label: Teable View API
  slug: teable-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teable/openapi/teable-view-api-openapi.yml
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
  domain: teable.io
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: teable.ai
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 16 02:28:57 2027 GMT
  host: teable.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 02:42:33 2027 GMT
  host: help.teable.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 05:59:43 2027 GMT
  host: app.teable.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Teable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teable, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Teable
provider_slug: teable
slug: teable-domain-security
source_filename: teable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teable.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 02:28:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.teable.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 02:42:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.teable.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 05:59:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: teable.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: teable.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teable/security/teable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- No-Code
- Database
- Airtable Alternative
- PostgreSQL
- Open Source
---

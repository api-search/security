---
api_specs:
- filename: taxi-conversion-api-openapi.yml
  format: yaml
  label: Taxi - Describe How Your APIs and Data Relate Conversion API
  slug: taxi-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxi/openapi/taxi-conversion-api-openapi.yml
- filename: taxi-queries-api-openapi.yml
  format: yaml
  label: Taxi - Describe How Your APIs and Data Relate Queries API
  slug: taxi-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxi/openapi/taxi-queries-api-openapi.yml
- filename: taxi-schemas-api-openapi.yml
  format: yaml
  label: Taxi - Describe How Your APIs and Data Relate Schemas API
  slug: taxi-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxi/openapi/taxi-schemas-api-openapi.yml
- filename: taxi-services-api-openapi.yml
  format: yaml
  label: Taxi - Describe How Your APIs and Data Relate Services API
  slug: taxi-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxi/openapi/taxi-services-api-openapi.yml
- filename: taxi-types-api-openapi.yml
  format: yaml
  label: Taxi - Describe How Your APIs and Data Relate Types API
  slug: taxi-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxi/openapi/taxi-types-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taxilang.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orbitalhq.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 14:14:40 2027 GMT
  host: taxilang.org
  hsts: true
  hsts_max_age: 31536000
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
- host: docs.taxilang.org
  https: false
  https_record:
    present: false
- cert_expires: Jan 28 01:13:47 2027 GMT
  host: orbitalhq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Taxi - Describe How Your APIs and Data Relate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taxi - Describe How Your APIs and Data Relate, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Taxi - Describe How Your APIs and Data Relate
provider_slug: taxi
slug: taxi-domain-security
source_filename: taxi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taxilang.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:14:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.taxilang.org\n  https_record:\n    present: false\n  https: false\n- host: orbitalhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: taxilang.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: orbitalhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taxi/security/taxi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Description
- Data Integration
- Open Source
- Query Language
- Schema
- Semantic
---

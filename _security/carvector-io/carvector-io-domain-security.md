---
api_specs:
- filename: carvector-io-dtc-api-openapi.yml
  format: yaml
  label: CarVector.io DTC API
  slug: carvector-io-dtc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-dtc-api-openapi.yml
- filename: carvector-io-meta-api-openapi.yml
  format: yaml
  label: CarVector.io Meta API
  slug: carvector-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-meta-api-openapi.yml
- filename: carvector-io-safety-api-openapi.yml
  format: yaml
  label: CarVector.io Safety API
  slug: carvector-io-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-safety-api-openapi.yml
- filename: carvector-io-vehicles-api-openapi.yml
  format: yaml
  label: CarVector.io Vehicles API
  slug: carvector-io-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: carvector.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 23:57:43 2027 GMT
  host: carvector.io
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
name: CarVector.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarVector.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CarVector.io
provider_slug: carvector-io
slug: carvector-io-domain-security
source_filename: carvector-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carvector.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:57:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: carvector.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carvector-io/security/carvector-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automotive
- Vehicle Data
- Vehicle Recalls
- Diagnostic Trouble Codes
- MCP
- Fleet Management
---

---
api_specs:
- filename: sahifa-pdf-api-openapi.yml
  format: yaml
  label: Sahifa PDF API
  slug: sahifa-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sahifa/openapi/sahifa-pdf-api-openapi.yml
- filename: sahifa-screenshots-api-openapi.yml
  format: yaml
  label: Sahifa Screenshots API
  slug: sahifa-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sahifa/openapi/sahifa-screenshots-api-openapi.yml
- filename: sahifa-status-api-openapi.yml
  format: yaml
  label: Sahifa Status API
  slug: sahifa-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sahifa/openapi/sahifa-status-api-openapi.yml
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
  domain: sahifa.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 04:19:04 2027 GMT
  host: sahifa.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 10:39:03 2027 GMT
  host: api.sahifa.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sahifa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sahifa, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sahifa
provider_slug: sahifa
slug: sahifa-domain-security
source_filename: sahifa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sahifa.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:19:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sahifa.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:39:03 2027 GMT\n  hsts: null\ndomains:\n- domain: sahifa.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sahifa/security/sahifa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- PDF
- Screenshots
- Saudi Arabia
- Cloud
---

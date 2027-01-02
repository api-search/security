---
api_specs:
- filename: preciser-chart-data-api-openapi.yml
  format: yaml
  label: Preciser Chart Data API
  slug: preciser-chart-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preciser/openapi/preciser-chart-data-api-openapi.yml
- filename: preciser-opp-team-data-api-openapi.yml
  format: yaml
  label: Preciser Opp Team Data API
  slug: preciser-opp-team-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preciser/openapi/preciser-opp-team-data-api-openapi.yml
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
  domain: preciser.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 16 13:27:57 2027 GMT
  host: preciser.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: plg-api.preciser.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Preciser Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Preciser, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Preciser
provider_slug: preciser
slug: preciser-domain-security
source_filename: preciser-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: preciser.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 13:27:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: plg-api.preciser.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: preciser.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preciser/security/preciser-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Sports Analytics
- Computer Vision
- Artificial Intelligence
- Video Analysis
- Statistics
- Basketball
- Baseball
- Data
---

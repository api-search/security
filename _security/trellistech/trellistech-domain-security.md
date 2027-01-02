---
api_specs:
- filename: trellistech-properties-api-openapi.yml
  format: yaml
  label: Trellis Properties API
  slug: trellistech-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellistech/openapi/trellistech-properties-api-openapi.yml
- filename: trellistech-tasks-api-openapi.yml
  format: yaml
  label: Trellis Tasks API
  slug: trellistech-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellistech/openapi/trellistech-tasks-api-openapi.yml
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
  domain: trellistech.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 22:41:39 2027 GMT
  host: www.trellistech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 12:55:31 2027 GMT
  host: docs.trellistech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 03:22:53 2027 GMT
  host: app.trellistech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trellis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trellis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trellis
provider_slug: trellistech
slug: trellistech-domain-security
source_filename: trellistech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trellistech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:41:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.trellistech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:55:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.trellistech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 03:22:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trellistech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/trellistech/security/trellistech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Property Management
- Vacation Rentals
- Short-Term Rental
- AI Agents
- Hospitality
- Task Management
- MCP
---

---
api_specs:
- filename: shotstack-create-api-openapi.yml
  format: yaml
  label: Shotstack Create API
  slug: shotstack-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotstack/openapi/shotstack-create-api-openapi.yml
- filename: shotstack-edit-api-openapi.yml
  format: yaml
  label: Shotstack Edit API
  slug: shotstack-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotstack/openapi/shotstack-edit-api-openapi.yml
- filename: shotstack-ingest-api-openapi.yml
  format: yaml
  label: Shotstack Ingest API
  slug: shotstack-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotstack/openapi/shotstack-ingest-api-openapi.yml
- filename: shotstack-serve-api-openapi.yml
  format: yaml
  label: Shotstack Serve API
  slug: shotstack-serve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotstack/openapi/shotstack-serve-api-openapi.yml
- filename: shotstack-templates-api-openapi.yml
  format: yaml
  label: Shotstack Templates API
  slug: shotstack-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotstack/openapi/shotstack-templates-api-openapi.yml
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
  domain: shotstack.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: shotstack.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.shotstack.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Shotstack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shotstack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shotstack
provider_slug: shotstack
slug: shotstack-domain-security
source_filename: shotstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shotstack.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: false\n- host: api.shotstack.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shotstack.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shotstack/security/shotstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Video Editing
- Media
- Rendering
- Generative AI
---

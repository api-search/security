---
api_specs:
- filename: aircube-aircube-api-api-openapi.yml
  format: yaml
  label: AirCube AirCube API
  slug: aircube-aircube-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircube/openapi/aircube-aircube-api-api-openapi.yml
- filename: aircube-models-api-openapi.yml
  format: yaml
  label: AirCube Models API
  slug: aircube-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircube/openapi/aircube-models-api-openapi.yml
- filename: aircube-qwen-image-api-openapi.yml
  format: yaml
  label: AirCube Qwen Image API
  slug: aircube-qwen-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircube/openapi/aircube-qwen-image-api-openapi.yml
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
  domain: aircube.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 12:10:24 2027 GMT
  host: aircube.ai
  hsts: false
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
- host: api.aircube.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AirCube Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AirCube, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AirCube
provider_slug: aircube
slug: aircube-domain-security
source_filename: aircube-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aircube.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:10:24 2027 GMT\n  hsts: false\n- host: api.aircube.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: aircube.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aircube/security/aircube-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Platform
- Media Generation
- Unified API
---

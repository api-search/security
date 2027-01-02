---
api_specs:
- filename: detail-x-ai-openapi.yml
  format: yaml
  label: Detail-X Public API
  slug: detail-x-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detail-x-ai/openapi/detail-x-ai-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: detail-x.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: detail-x.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Detail-X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Detail-X, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Detail-X
provider_slug: detail-x-ai
slug: detail-x-ai-domain-security
source_filename: detail-x-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: detail-x.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: detail-x.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/detail-x-ai/security/detail-x-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Video
- Video Upscaling
- Artificial Intelligence
- Super Resolution
- Frame Interpolation
- Media Processing
- MCP
---

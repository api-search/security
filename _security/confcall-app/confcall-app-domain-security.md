---
api_specs:
- filename: confcall-app-artifacts-api-openapi.yml
  format: yaml
  label: confcall Artifacts API
  slug: confcall-app-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-artifacts-api-openapi.yml
- filename: confcall-app-embed-api-openapi.yml
  format: yaml
  label: confcall Embed API
  slug: confcall-app-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-embed-api-openapi.yml
- filename: confcall-app-recordings-api-openapi.yml
  format: yaml
  label: confcall Recordings API
  slug: confcall-app-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-recordings-api-openapi.yml
- filename: confcall-app-rooms-api-openapi.yml
  format: yaml
  label: confcall Rooms API
  slug: confcall-app-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-rooms-api-openapi.yml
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
  domain: confcall.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 01:54:22 2027 GMT
  host: confcall.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 06:12:41 2027 GMT
  host: docs.confcall.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 12:47:20 2027 GMT
  host: mcp.confcall.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: confcall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for confcall, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: confcall
provider_slug: confcall-app
slug: confcall-app-domain-security
source_filename: confcall-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: confcall.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 01:54:22 2027 GMT\n  hsts: false\n- host: docs.confcall.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:12:41 2027 GMT\n  hsts: false\n- host: mcp.confcall.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 12:47:20 2027 GMT\n  hsts: null\ndomains:\n- domain: confcall.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/confcall-app/security/confcall-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Video Conferencing
- AI Agents
- Embeddable Widgets
- Telephony
- Transcription
- MCP
- Communications
---

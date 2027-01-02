---
api_specs:
- filename: usecircles-app-connect-api-openapi.yml
  format: yaml
  label: Circles Connect API
  slug: usecircles-app-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-connect-api-openapi.yml
- filename: usecircles-app-media-api-openapi.yml
  format: yaml
  label: Circles Media API
  slug: usecircles-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-media-api-openapi.yml
- filename: usecircles-app-reads-api-openapi.yml
  format: yaml
  label: Circles Reads API
  slug: usecircles-app-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-reads-api-openapi.yml
- filename: usecircles-app-targets-api-openapi.yml
  format: yaml
  label: Circles Targets API
  slug: usecircles-app-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-targets-api-openapi.yml
- filename: usecircles-app-writes-api-openapi.yml
  format: yaml
  label: Circles Writes API
  slug: usecircles-app-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-writes-api-openapi.yml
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
  domain: usecircles.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 19:29:50 2027 GMT
  host: usecircles.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Circles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Circles, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Circles
provider_slug: usecircles-app
slug: usecircles-app-domain-security
source_filename: usecircles-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usecircles.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:29:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usecircles.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usecircles-app/security/usecircles-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- WhatsApp
- Messaging
- AI Assistant
- MCP
- OAuth
- Chat
- Voice Transcription
- Personal Messaging
- Remote MCP Server
---

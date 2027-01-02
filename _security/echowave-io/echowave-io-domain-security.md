---
api_specs:
- filename: echowave-io-account-api-openapi.yml
  format: yaml
  label: EchoWave Account API
  slug: echowave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-account-api-openapi.yml
- filename: echowave-io-clips-api-openapi.yml
  format: yaml
  label: EchoWave Clips API
  slug: echowave-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-clips-api-openapi.yml
- filename: echowave-io-media-api-openapi.yml
  format: yaml
  label: EchoWave Media API
  slug: echowave-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-media-api-openapi.yml
- filename: echowave-io-projects-api-openapi.yml
  format: yaml
  label: EchoWave Projects API
  slug: echowave-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-projects-api-openapi.yml
- filename: echowave-io-renders-api-openapi.yml
  format: yaml
  label: EchoWave Renders API
  slug: echowave-io-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-renders-api-openapi.yml
- filename: echowave-io-segments-api-openapi.yml
  format: yaml
  label: EchoWave Segments API
  slug: echowave-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-segments-api-openapi.yml
- filename: echowave-io-status-api-openapi.yml
  format: yaml
  label: EchoWave Status API
  slug: echowave-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-status-api-openapi.yml
- filename: echowave-io-stock-api-openapi.yml
  format: yaml
  label: EchoWave Stock API
  slug: echowave-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-stock-api-openapi.yml
- filename: echowave-io-subtitles-api-openapi.yml
  format: yaml
  label: EchoWave Subtitles API
  slug: echowave-io-subtitles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-subtitles-api-openapi.yml
- filename: echowave-io-templates-api-openapi.yml
  format: yaml
  label: EchoWave Templates API
  slug: echowave-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-templates-api-openapi.yml
- filename: echowave-io-tools-api-openapi.yml
  format: yaml
  label: EchoWave Tools API
  slug: echowave-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-tools-api-openapi.yml
- filename: echowave-io-voices-api-openapi.yml
  format: yaml
  label: EchoWave Voices API
  slug: echowave-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-voices-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - mcp
      - a2a
      target: echowave.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: echowave.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 00:09:18 2027 GMT
  host: echowave.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EchoWave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EchoWave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: EchoWave
provider_slug: echowave-io
slug: echowave-io-domain-security
source_filename: echowave-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: echowave.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 00:09:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: echowave.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: echowave.io\n      alpn:\n      - mcp\n      - a2a\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/echowave-io/security/echowave-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Video Editing
- Video Rendering
- Audio
- Subtitles
- Text-to-Speech
- MCP
- AI Video
---

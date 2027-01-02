---
api_specs:
- filename: kaptionai-com-mcp-api-openapi.yml
  format: yaml
  label: Kaption AI MCP API
  slug: kaptionai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaptionai-com/openapi/kaptionai-com-mcp-api-openapi.yml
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
  domain: kaptionai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - zoom
hosts:
- cert_expires: Feb 13 16:50:15 2027 GMT
  host: kaptionai.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:39:10 2027 GMT
  host: mcp.kaptionai.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kaption AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaption AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kaption AI
provider_slug: kaptionai-com
slug: kaptionai-com-domain-security
source_filename: kaptionai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaptionai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:50:15 2027 GMT\n  hsts: false\n- host: mcp.kaptionai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:39:10 2027 GMT\n  hsts: false\ndomains:\n- domain: kaptionai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaptionai-com/security/kaptionai-com-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Assistant
- Transcription
- Call Recording
- Translation
- Scheduling
- Backups
---

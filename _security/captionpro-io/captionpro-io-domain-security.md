---
api_specs:
- filename: captionpro-io-mcp-api-openapi.yml
  format: yaml
  label: CaptionPro MCP API
  slug: captionpro-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captionpro-io/openapi/captionpro-io-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: captionpro.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 16:01:35 2027 GMT
  host: captionpro.io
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
name: CaptionPro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CaptionPro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CaptionPro
provider_slug: captionpro-io
slug: captionpro-io-domain-security
source_filename: captionpro-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: captionpro.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 16:01:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: captionpro.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/captionpro-io/security/captionpro-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Captions
- Subtitles
- Video
- Speech-to-Text
- Transcription
- MCP
- AI Agents
---

---
api_specs:
- filename: assemblyai-transcript-api-openapi.yml
  format: yaml
  label: AssemblyAI Transcript API
  slug: assemblyai-transcript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assemblyai/openapi/assemblyai-transcript-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: assemblyai.com
  spf: true
hosts:
- cert_expires: Mar  1 19:23:44 2027 GMT
  host: www.assemblyai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.assemblyai.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AssemblyAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AssemblyAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AssemblyAI
provider_slug: assemblyai
slug: assemblyai-domain-security
source_filename: assemblyai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.assemblyai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.assemblyai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: assemblyai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assemblyai/security/assemblyai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Audio
- Speech
- Transcription
- Speech-to-Text
- Voice
- Real-Time
- Voice AI
---

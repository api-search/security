---
api_specs:
- filename: acemusic-ai-dl-api-openapi.yml
  format: yaml
  label: ACE Music Dl API
  slug: acemusic-ai-dl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-dl-api-openapi.yml
- filename: acemusic-ai-guide-api-openapi.yml
  format: yaml
  label: ACE Music Guide API
  slug: acemusic-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-guide-api-openapi.yml
- filename: acemusic-ai-tasks-api-openapi.yml
  format: yaml
  label: ACE Music Tasks API
  slug: acemusic-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-tasks-api-openapi.yml
- filename: acemusic-ai-uploads-api-openapi.yml
  format: yaml
  label: ACE Music Uploads API
  slug: acemusic-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acemusic.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 04:22:40 2027 GMT
  host: acemusic.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: ACE Music Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACE Music, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ACE Music
provider_slug: acemusic-ai
slug: acemusic-ai-domain-security
source_filename: acemusic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acemusic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:22:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acemusic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acemusic-ai/security/acemusic-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Music
- Generative AI
- Audio
- Music Generation
- Transcription
- MCP
- AI
---

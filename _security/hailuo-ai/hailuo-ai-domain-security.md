---
api_specs:
- filename: hailuo-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Hailuo AI / MiniMax Chat Completions API
  slug: hailuo-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hailuo-ai/openapi/hailuo-ai-chat-completions-api-openapi.yml
- filename: hailuo-ai-files-api-openapi.yml
  format: yaml
  label: Hailuo AI / MiniMax Files API
  slug: hailuo-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hailuo-ai/openapi/hailuo-ai-files-api-openapi.yml
- filename: hailuo-ai-music-generation-api-openapi.yml
  format: yaml
  label: Hailuo AI / MiniMax Music Generation API
  slug: hailuo-ai-music-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hailuo-ai/openapi/hailuo-ai-music-generation-api-openapi.yml
- filename: hailuo-ai-text-to-speech-api-openapi.yml
  format: yaml
  label: Hailuo AI / MiniMax Text to Speech API
  slug: hailuo-ai-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hailuo-ai/openapi/hailuo-ai-text-to-speech-api-openapi.yml
- filename: hailuo-ai-video-generation-api-openapi.yml
  format: yaml
  label: Hailuo AI / MiniMax Video Generation API
  slug: hailuo-ai-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hailuo-ai/openapi/hailuo-ai-video-generation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - alb-5wxesx27onoewtiobw.us-east-1.alb.aliyuncsslbintl.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: minimax.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 01:35:09 2027 GMT
  host: www.minimax.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 01:35:09 2027 GMT
  host: platform.minimax.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 01:35:09 2027 GMT
  host: api.minimax.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MiniMax AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MiniMax AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: MiniMax AI
provider_slug: hailuo-ai
slug: hailuo-ai-domain-security
source_filename: hailuo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.minimax.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:35:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.minimax.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:35:09 2027 GMT\n  hsts: null\n- host: api.minimax.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:35:09 2027 GMT\n  hsts: null\ndomains:\n- domain: minimax.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - alb-5wxesx27onoewtiobw.us-east-1.alb.aliyuncsslbintl.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hailuo-ai/security/hailuo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Video Generation
- AI Video
- Generative AI
- Image-to-Video
- Text-to-Speech
- LLM
- Foundation Models
- Real-Time
---

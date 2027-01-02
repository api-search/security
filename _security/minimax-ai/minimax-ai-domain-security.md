---
api_specs:
- filename: minimax-ai-files-api-openapi.yml
  format: yaml
  label: MiniMax Files API
  slug: minimax-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minimax-ai/openapi/minimax-ai-files-api-openapi.yml
- filename: minimax-ai-image-api-openapi.yml
  format: yaml
  label: MiniMax Image API
  slug: minimax-ai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minimax-ai/openapi/minimax-ai-image-api-openapi.yml
- filename: minimax-ai-music-api-openapi.yml
  format: yaml
  label: MiniMax Music API
  slug: minimax-ai-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minimax-ai/openapi/minimax-ai-music-api-openapi.yml
- filename: minimax-ai-text-generation-api-openapi.yml
  format: yaml
  label: MiniMax Text Generation API
  slug: minimax-ai-text-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minimax-ai/openapi/minimax-ai-text-generation-api-openapi.yml
- filename: minimax-ai-text-to-audio-api-openapi.yml
  format: yaml
  label: MiniMax Text to Audio API
  slug: minimax-ai-text-to-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minimax-ai/openapi/minimax-ai-text-to-audio-api-openapi.yml
- filename: minimax-ai-video-api-openapi.yml
  format: yaml
  label: MiniMax Video API
  slug: minimax-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minimax-ai/openapi/minimax-ai-video-api-openapi.yml
- filename: minimax-ai-voice-api-openapi.yml
  format: yaml
  label: MiniMax Voice API
  slug: minimax-ai-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minimax-ai/openapi/minimax-ai-voice-api-openapi.yml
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
name: MiniMax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MiniMax, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: MiniMax
provider_slug: minimax-ai
slug: minimax-ai-domain-security
source_filename: minimax-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.minimax.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:35:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.minimax.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:35:09 2027 GMT\n  hsts: null\n- host: api.minimax.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:35:09 2027 GMT\n  hsts: null\ndomains:\n- domain: minimax.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - alb-5wxesx27onoewtiobw.us-east-1.alb.aliyuncsslbintl.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/minimax-ai/security/minimax-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- LLM
- Inference
- Multi-Modal
- Voice
- Video
- Music
- Image
---

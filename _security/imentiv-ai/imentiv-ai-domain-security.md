---
api_specs:
- filename: imentiv-ai-ai-insights-api-api-openapi.yml
  format: yaml
  label: Imentiv AI AI Insights API
  slug: imentiv-ai-ai-insights-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imentiv-ai/openapi/imentiv-ai-ai-insights-api-api-openapi.yml
- filename: imentiv-ai-audio-emotion-api-api-openapi.yml
  format: yaml
  label: Imentiv AI Audio Emotion API
  slug: imentiv-ai-audio-emotion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imentiv-ai/openapi/imentiv-ai-audio-emotion-api-api-openapi.yml
- filename: imentiv-ai-image-emotion-api-api-openapi.yml
  format: yaml
  label: Imentiv AI Image Emotion API
  slug: imentiv-ai-image-emotion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imentiv-ai/openapi/imentiv-ai-image-emotion-api-api-openapi.yml
- filename: imentiv-ai-report-api-api-openapi.yml
  format: yaml
  label: Imentiv AI Report API
  slug: imentiv-ai-report-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imentiv-ai/openapi/imentiv-ai-report-api-api-openapi.yml
- filename: imentiv-ai-text-emotion-api-api-openapi.yml
  format: yaml
  label: Imentiv AI Text Emotion API
  slug: imentiv-ai-text-emotion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imentiv-ai/openapi/imentiv-ai-text-emotion-api-api-openapi.yml
- filename: imentiv-ai-video-emotion-api-api-openapi.yml
  format: yaml
  label: Imentiv AI Video Emotion API
  slug: imentiv-ai-video-emotion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imentiv-ai/openapi/imentiv-ai-video-emotion-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: imentiv.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 10:06:01 2027 GMT
  host: imentiv.ai
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 05:45:32 2027 GMT
  host: api.imentiv.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Imentiv AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imentiv AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Imentiv AI
provider_slug: imentiv-ai
slug: imentiv-ai-domain-security
source_filename: imentiv-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imentiv.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:06:01 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.imentiv.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:45:32 2027 GMT\n  hsts: null\ndomains:\n- domain: imentiv.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imentiv-ai/security/imentiv-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Emotion Detection
- Machine Learning
- Video Analysis
---

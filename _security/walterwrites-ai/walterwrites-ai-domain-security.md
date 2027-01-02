---
api_specs:
- filename: walterwrites-ai-ai-detector-api-openapi.yml
  format: yaml
  label: Walter Writes AI AI Detector API
  slug: walterwrites-ai-ai-detector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walterwrites-ai/openapi/walterwrites-ai-ai-detector-api-openapi.yml
- filename: walterwrites-ai-ai-image-detector-api-openapi.yml
  format: yaml
  label: Walter Writes AI AI Image Detector API
  slug: walterwrites-ai-ai-image-detector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walterwrites-ai/openapi/walterwrites-ai-ai-image-detector-api-openapi.yml
- filename: walterwrites-ai-ai-voice-detector-api-openapi.yml
  format: yaml
  label: Walter Writes AI AI Voice Detector API
  slug: walterwrites-ai-ai-voice-detector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walterwrites-ai/openapi/walterwrites-ai-ai-voice-detector-api-openapi.yml
- filename: walterwrites-ai-async-jobs-api-openapi.yml
  format: yaml
  label: Walter Writes AI Async Jobs API
  slug: walterwrites-ai-async-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walterwrites-ai/openapi/walterwrites-ai-async-jobs-api-openapi.yml
- filename: walterwrites-ai-grammar-checker-api-openapi.yml
  format: yaml
  label: Walter Writes AI Grammar Checker API
  slug: walterwrites-ai-grammar-checker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walterwrites-ai/openapi/walterwrites-ai-grammar-checker-api-openapi.yml
- filename: walterwrites-ai-humanizer-api-openapi.yml
  format: yaml
  label: Walter Writes AI Humanizer API
  slug: walterwrites-ai-humanizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walterwrites-ai/openapi/walterwrites-ai-humanizer-api-openapi.yml
- filename: walterwrites-ai-plagiarism-checker-api-openapi.yml
  format: yaml
  label: Walter Writes AI Plagiarism Checker API
  slug: walterwrites-ai-plagiarism-checker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walterwrites-ai/openapi/walterwrites-ai-plagiarism-checker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: walterwrites.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb 19 21:29:11 2027 GMT
  host: walterwrites.ai
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 16 01:26:19 2027 GMT
  host: docs.walterwrites.ai
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 13 07:09:18 2027 GMT
  host: developer-portal.walterwrites.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Walter Writes AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Walter Writes AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Walter Writes AI
provider_slug: walterwrites-ai
slug: walterwrites-ai-domain-security
source_filename: walterwrites-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: walterwrites.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 21:29:11 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.walterwrites.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 01:26:19 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developer-portal.walterwrites.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:09:18 2027 GMT\n  hsts: null\ndomains:\n- domain: walterwrites.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/walterwrites-ai/security/walterwrites-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Writing
- Text Humanizer
- Grammar Checker
- Plagiarism Detection
- AI Detector
- Writing Tools
---

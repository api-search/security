---
api_specs:
- filename: simplismart-chat-completion-api-openapi.yml
  format: yaml
  label: Simplismart Chat Completion API
  slug: simplismart-chat-completion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplismart/openapi/simplismart-chat-completion-api-openapi.yml
- filename: simplismart-flux-training-api-openapi.yml
  format: yaml
  label: Simplismart Flux Training API
  slug: simplismart-flux-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplismart/openapi/simplismart-flux-training-api-openapi.yml
- filename: simplismart-llm-api-openapi.yml
  format: yaml
  label: Simplismart Llm API
  slug: simplismart-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplismart/openapi/simplismart-llm-api-openapi.yml
- filename: simplismart-metrics-api-openapi.yml
  format: yaml
  label: Simplismart Metrics API
  slug: simplismart-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplismart/openapi/simplismart-metrics-api-openapi.yml
- filename: simplismart-model-api-openapi.yml
  format: yaml
  label: Simplismart Model API
  slug: simplismart-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplismart/openapi/simplismart-model-api-openapi.yml
- filename: simplismart-speech-to-text-api-openapi.yml
  format: yaml
  label: Simplismart Speech to Text API
  slug: simplismart-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplismart/openapi/simplismart-speech-to-text-api-openapi.yml
- filename: simplismart-training-api-openapi.yml
  format: yaml
  label: Simplismart Training API
  slug: simplismart-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplismart/openapi/simplismart-training-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:devansh@simplismart.ai"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: simplismart.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simplismart.live
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 23 12:32:16 2027 GMT
  host: www.simplismart.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 18:14:12 2027 GMT
  host: docs.simplismart.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 14:46:20 2027 GMT
  host: api.simplismart.live
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Simplismart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simplismart, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Simplismart
provider_slug: simplismart
slug: simplismart-domain-security
source_filename: simplismart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.simplismart.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 12:32:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.simplismart.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:14:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.simplismart.live\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 14:46:20 2027 GMT\n  hsts: null\ndomains:\n- domain: simplismart.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:devansh@simplismart.ai\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: simplismart.live\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplismart/security/simplismart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- LLM
- Model Deployment
- Fine-Tuning
- MLOps
- GPU
- Speech-to-Text
- Image Generation
---

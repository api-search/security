---
api_specs:
- filename: adaptive-ml-artifacts-rest-api-openapi.yml
  format: yaml
  label: Adaptive ML artifacts::rest API
  slug: adaptive-ml-artifacts-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-artifacts-rest-api-openapi.yml
- filename: adaptive-ml-chunked-upload-api-openapi.yml
  format: yaml
  label: Adaptive ML Chunked Upload API
  slug: adaptive-ml-chunked-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-chunked-upload-api-openapi.yml
- filename: adaptive-ml-completions-api-openapi.yml
  format: yaml
  label: Adaptive ML Completions API
  slug: adaptive-ml-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-completions-api-openapi.yml
- filename: adaptive-ml-datasets-api-openapi.yml
  format: yaml
  label: Adaptive ML Datasets API
  slug: adaptive-ml-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-datasets-api-openapi.yml
- filename: adaptive-ml-embeddings-api-openapi.yml
  format: yaml
  label: Adaptive ML Embeddings API
  slug: adaptive-ml-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-embeddings-api-openapi.yml
- filename: adaptive-ml-feedback-api-openapi.yml
  format: yaml
  label: Adaptive ML Feedback API
  slug: adaptive-ml-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-feedback-api-openapi.yml
- filename: adaptive-ml-image-rest-api-openapi.yml
  format: yaml
  label: Adaptive ML image::rest API
  slug: adaptive-ml-image-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-image-rest-api-openapi.yml
- filename: adaptive-ml-interactions-api-openapi.yml
  format: yaml
  label: Adaptive ML Interactions API
  slug: adaptive-ml-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-interactions-api-openapi.yml
- filename: adaptive-ml-recipes-api-openapi.yml
  format: yaml
  label: Adaptive ML Recipes API
  slug: adaptive-ml-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-ml/openapi/adaptive-ml-recipes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adaptive-ml.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  5 14:28:23 2027 GMT
  host: www.adaptive-ml.com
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
- cert_expires: Jan 16 04:58:37 2027 GMT
  host: docs.adaptive-ml.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Adaptive ML Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adaptive ML, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Adaptive ML
provider_slug: adaptive-ml
slug: adaptive-ml-domain-security
source_filename: adaptive-ml-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adaptive-ml.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:28:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.adaptive-ml.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 04:58:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: adaptive-ml.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adaptive-ml/security/adaptive-ml-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- Fine-Tuning
- Reinforcement Learning
- Model Evaluation
- Inference
- OpenAI-Compatible
- MLOps
---

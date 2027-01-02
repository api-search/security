---
api_specs:
- filename: wombo-images-api-openapi.yml
  format: yaml
  label: Wombo Images API
  slug: wombo-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wombo/openapi/wombo-images-api-openapi.yml
- filename: wombo-models-api-openapi.yml
  format: yaml
  label: Wombo Models API
  slug: wombo-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wombo/openapi/wombo-models-api-openapi.yml
- filename: wombo-predictions-api-openapi.yml
  format: yaml
  label: Wombo Predictions API
  slug: wombo-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wombo/openapi/wombo-predictions-api-openapi.yml
- filename: wombo-chat-completions-api-openapi.yml
  format: yaml
  label: Wombo Chat Completions API
  slug: wombo-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wombo/openapi/wombo-chat-completions-api-openapi.yml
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
  domain: w.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 02:39:09 2027 GMT
  host: w.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 03:53:46 2027 GMT
  host: docs.w.ai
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
- cert_expires: Feb 17 08:56:21 2027 GMT
  host: api.w.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wombo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wombo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Wombo
provider_slug: wombo
slug: wombo-domain-security
source_filename: wombo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: w.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:39:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.w.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 03:53:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.w.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:56:21 2027 GMT\n  hsts: false\ndomains:\n- domain: w.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wombo/security/wombo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- LLM
- Image Generation
- Generative AI
- Decentralized Compute
- GPU
- OpenAI-Compatible
---

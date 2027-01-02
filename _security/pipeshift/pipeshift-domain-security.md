---
api_specs:
- filename: pipeshift-audio-api-openapi.yml
  format: yaml
  label: Pipeshift Audio API
  slug: pipeshift-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-audio-api-openapi.yml
- filename: pipeshift-chat-api-openapi.yml
  format: yaml
  label: Pipeshift Chat API
  slug: pipeshift-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-chat-api-openapi.yml
- filename: pipeshift-embedding-generation-api-openapi.yml
  format: yaml
  label: Pipeshift Embedding Generation API
  slug: pipeshift-embedding-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-embedding-generation-api-openapi.yml
- filename: pipeshift-fastapi-api-openapi.yml
  format: yaml
  label: Pipeshift Fast API
  slug: pipeshift-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-fastapi-api-openapi.yml
- filename: pipeshift-pipeshift-inference-api-api-openapi.yml
  format: yaml
  label: Pipeshift Pipeshift Inference API
  slug: pipeshift-pipeshift-inference-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-pipeshift-inference-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pipeshift.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 09:17:53 2027 GMT
  host: pipeshift.com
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
name: Pipeshift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipeshift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Pipeshift
provider_slug: pipeshift
slug: pipeshift-domain-security
source_filename: pipeshift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipeshift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:17:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pipeshift.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipeshift/security/pipeshift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Inference
- Artificial Intelligence
- LLM
- Machine Learning
- Model Deployment
- Speech-to-Text
- Embeddings
- Company
---

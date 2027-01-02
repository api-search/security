---
api_specs:
- filename: fastrouter-audio-api-openapi.yml
  format: yaml
  label: Fastrouter Audio API
  slug: fastrouter-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-audio-api-openapi.yml
- filename: fastrouter-batches-api-openapi.yml
  format: yaml
  label: Fastrouter Batches API
  slug: fastrouter-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-batches-api-openapi.yml
- filename: fastrouter-embeddings-api-openapi.yml
  format: yaml
  label: Fastrouter Embeddings API
  slug: fastrouter-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-embeddings-api-openapi.yml
- filename: fastrouter-files-api-openapi.yml
  format: yaml
  label: Fastrouter Files API
  slug: fastrouter-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-files-api-openapi.yml
- filename: fastrouter-generation-api-openapi.yml
  format: yaml
  label: Fastrouter Generation API
  slug: fastrouter-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-generation-api-openapi.yml
- filename: fastrouter-getasyncresponse-api-openapi.yml
  format: yaml
  label: Fastrouter Get Async Response API
  slug: fastrouter-getasyncresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-getasyncresponse-api-openapi.yml
- filename: fastrouter-getprompttoaudioresponse-api-openapi.yml
  format: yaml
  label: Fastrouter Get Prompt To Audio Response API
  slug: fastrouter-getprompttoaudioresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-getprompttoaudioresponse-api-openapi.yml
- filename: fastrouter-images-api-openapi.yml
  format: yaml
  label: Fastrouter Images API
  slug: fastrouter-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-images-api-openapi.yml
- filename: fastrouter-model-api-openapi.yml
  format: yaml
  label: Fastrouter Model API
  slug: fastrouter-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-model-api-openapi.yml
- filename: fastrouter-models-api-openapi.yml
  format: yaml
  label: Fastrouter Models API
  slug: fastrouter-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-models-api-openapi.yml
- filename: fastrouter-moderations-api-openapi.yml
  format: yaml
  label: Fastrouter Moderations API
  slug: fastrouter-moderations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-moderations-api-openapi.yml
- filename: fastrouter-responses-api-openapi.yml
  format: yaml
  label: Fastrouter Responses API
  slug: fastrouter-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-responses-api-openapi.yml
- filename: fastrouter-videos-api-openapi.yml
  format: yaml
  label: Fastrouter Videos API
  slug: fastrouter-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-videos-api-openapi.yml
- filename: fastrouter-chat-completions-api-openapi.yml
  format: yaml
  label: Fastrouter Chat Completions API
  slug: fastrouter-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-chat-completions-api-openapi.yml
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
  domain: fastrouter.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 03:14:05 2027 GMT
  host: fastrouter.ai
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
- cert_expires: Jan 28 14:40:25 2027 GMT
  host: docs.fastrouter.ai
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
- cert_expires: Feb 18 03:28:02 2027 GMT
  host: api.fastrouter.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fastrouter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fastrouter, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fastrouter
provider_slug: fastrouter
slug: fastrouter-domain-security
source_filename: fastrouter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastrouter.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 03:14:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fastrouter.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:40:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fastrouter.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:28:02 2027 GMT\n  hsts: null\ndomains:\n- domain: fastrouter.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastrouter/security/fastrouter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- API Gateway
- LLM
- Enterprise
---

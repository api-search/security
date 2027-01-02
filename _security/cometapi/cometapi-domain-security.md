---
api_specs:
- filename: cometapi-models-api-openapi.yml
  format: yaml
  label: CometAPI Models API
  slug: cometapi-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometapi/openapi/cometapi-models-api-openapi.yml
- filename: cometapi-audio-api-openapi.yml
  format: yaml
  label: CometAPI Audio API
  slug: cometapi-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometapi/openapi/cometapi-audio-api-openapi.yml
- filename: cometapi-embeddings-api-openapi.yml
  format: yaml
  label: CometAPI Embeddings API
  slug: cometapi-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometapi/openapi/cometapi-embeddings-api-openapi.yml
- filename: cometapi-images-api-openapi.yml
  format: yaml
  label: CometAPI Images API
  slug: cometapi-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometapi/openapi/cometapi-images-api-openapi.yml
- filename: cometapi-video-api-openapi.yml
  format: yaml
  label: CometAPI Video API
  slug: cometapi-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometapi/openapi/cometapi-video-api-openapi.yml
- filename: cometapi-chat-completions-api-openapi.yml
  format: yaml
  label: CometAPI Chat Completions API
  slug: cometapi-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometapi/openapi/cometapi-chat-completions-api-openapi.yml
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
  domain: cometapi.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: www.cometapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 20:02:28 2027 GMT
  host: apidoc.cometapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:04:03 2027 GMT
  host: api.cometapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CometAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CometAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CometAPI
provider_slug: cometapi
slug: cometapi-domain-security
source_filename: cometapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cometapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: false\n- host: apidoc.cometapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:02:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cometapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:04:03 2027 GMT\n  hsts: null\ndomains:\n- domain: cometapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cometapi/security/cometapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Aggregator
- Audio
- Chat
- Embeddings
- Generative AI
- Image
- LLM
- Multi-Model
- OpenAI-Compatible
- Video
---

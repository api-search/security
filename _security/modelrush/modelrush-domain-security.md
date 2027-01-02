---
api_specs:
- filename: modelrush-audio-api-openapi.yml
  format: yaml
  label: ModelRush Audio API
  slug: modelrush-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-audio-api-openapi.yml
- filename: modelrush-discovery-api-openapi.yml
  format: yaml
  label: ModelRush Discovery API
  slug: modelrush-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-discovery-api-openapi.yml
- filename: modelrush-images-api-openapi.yml
  format: yaml
  label: ModelRush Images API
  slug: modelrush-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-images-api-openapi.yml
- filename: modelrush-predictions-api-openapi.yml
  format: yaml
  label: ModelRush Predictions API
  slug: modelrush-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-predictions-api-openapi.yml
- filename: modelrush-uploads-api-openapi.yml
  format: yaml
  label: ModelRush Uploads API
  slug: modelrush-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-uploads-api-openapi.yml
- filename: modelrush-video-api-openapi.yml
  format: yaml
  label: ModelRush Video API
  slug: modelrush-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-video-api-openapi.yml
- filename: modelrush-webhooks-api-openapi.yml
  format: yaml
  label: ModelRush Webhooks API
  slug: modelrush-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-webhooks-api-openapi.yml
- filename: modelrush-chat-completions-api-openapi.yml
  format: yaml
  label: ModelRush Chat Completions API
  slug: modelrush-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelrush/openapi/modelrush-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: modelrush.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 06:56:31 2027 GMT
  host: modelrush.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 21:03:26 2027 GMT
  host: api.modelrush.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ModelRush Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ModelRush, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ModelRush
provider_slug: modelrush
slug: modelrush-domain-security
source_filename: modelrush-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modelrush.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:56:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.modelrush.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:03:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: modelrush.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modelrush/security/modelrush-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- Multi-Modal
- Model Hosting
- Speech
- Image Generation
---

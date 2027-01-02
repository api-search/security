---
api_specs:
- filename: nscale-completions-api-openapi.yml
  format: yaml
  label: Nscale Completions API
  slug: nscale-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nscale/openapi/nscale-completions-api-openapi.yml
- filename: nscale-embeddings-api-openapi.yml
  format: yaml
  label: Nscale Embeddings API
  slug: nscale-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nscale/openapi/nscale-embeddings-api-openapi.yml
- filename: nscale-images-api-openapi.yml
  format: yaml
  label: Nscale Images API
  slug: nscale-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nscale/openapi/nscale-images-api-openapi.yml
- filename: nscale-models-api-openapi.yml
  format: yaml
  label: Nscale Models API
  slug: nscale-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nscale/openapi/nscale-models-api-openapi.yml
- filename: nscale-chat-completions-api-openapi.yml
  format: yaml
  label: Nscale Chat Completions API
  slug: nscale-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nscale/openapi/nscale-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nscale.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jan 25 00:01:10 2027 GMT
  host: www.nscale.com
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
- cert_expires: Feb  6 08:20:00 2027 GMT
  host: docs.nscale.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 17:13:30 2027 GMT
  host: inference.api.nscale.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nscale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nscale, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Nscale
provider_slug: nscale
slug: nscale-domain-security
source_filename: nscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nscale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:01:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:20:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: inference.api.nscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:13:30 2027 GMT\n  hsts: null\ndomains:\n- domain: nscale.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nscale/security/nscale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- GPU
- Inference
- Serverless
- Cloud Compute
- Real-Time
---

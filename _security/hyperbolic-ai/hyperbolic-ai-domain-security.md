---
api_specs:
- filename: hyperbolic-ai-audio-generation-api-openapi.yml
  format: yaml
  label: Hyperbolic Audio Generation API
  slug: hyperbolic-ai-audio-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbolic-ai/openapi/hyperbolic-ai-audio-generation-api-openapi.yml
- filename: hyperbolic-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Hyperbolic Chat Completions API
  slug: hyperbolic-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbolic-ai/openapi/hyperbolic-ai-chat-completions-api-openapi.yml
- filename: hyperbolic-ai-completions-api-openapi.yml
  format: yaml
  label: Hyperbolic Completions API
  slug: hyperbolic-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbolic-ai/openapi/hyperbolic-ai-completions-api-openapi.yml
- filename: hyperbolic-ai-image-generation-api-openapi.yml
  format: yaml
  label: Hyperbolic Image Generation API
  slug: hyperbolic-ai-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbolic-ai/openapi/hyperbolic-ai-image-generation-api-openapi.yml
- filename: hyperbolic-ai-models-api-openapi.yml
  format: yaml
  label: Hyperbolic Models API
  slug: hyperbolic-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbolic-ai/openapi/hyperbolic-ai-models-api-openapi.yml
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
  domain: hyperbolic.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperbolic.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 28 12:59:20 2027 GMT
  host: www.hyperbolic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 07:36:02 2027 GMT
  host: docs.hyperbolic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 17:48:51 2027 GMT
  host: api.hyperbolic.xyz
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
name: Hyperbolic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperbolic, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hyperbolic
provider_slug: hyperbolic-ai
slug: hyperbolic-ai-domain-security
source_filename: hyperbolic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hyperbolic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:59:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.hyperbolic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:36:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hyperbolic.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:48:51 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperbolic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hyperbolic.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperbolic-ai/security/hyperbolic-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Compute
- Decentralized
- DePIN
- GPU
- Image Generation
- Inference
- LLM
- Marketplace
- Open Source
---

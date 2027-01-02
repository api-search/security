---
api_specs:
- filename: sutra-ai-models-api-openapi.yml
  format: yaml
  label: SUTRA (Two AI) Models API
  slug: sutra-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sutra-ai/openapi/sutra-ai-models-api-openapi.yml
- filename: sutra-ai-chat-completions-api-openapi.yml
  format: yaml
  label: SUTRA (Two AI) Chat Completions API
  slug: sutra-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sutra-ai/openapi/sutra-ai-chat-completions-api-openapi.yml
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
  domain: two.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 08:23:34 2027 GMT
  host: www.two.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: docs.two.ai
  https: false
  https_record:
    present: false
- host: api.two.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SUTRA (Two AI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SUTRA (Two AI), probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SUTRA (Two AI)
provider_slug: sutra-ai
slug: sutra-ai-domain-security
source_filename: sutra-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.two.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:23:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.two.ai\n  https_record:\n    present: false\n  https: false\n- host: api.two.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: two.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sutra-ai/security/sutra-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Multilingual
- Inference
- Reasoning
- Real-Time
- Foundation Models
---

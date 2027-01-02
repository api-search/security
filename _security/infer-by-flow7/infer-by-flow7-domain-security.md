---
api_specs:
- filename: infer-by-flow7-catalog-api-openapi.yml
  format: yaml
  label: Infer by Flow7 Catalog API
  slug: infer-by-flow7-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infer-by-flow7/openapi/infer-by-flow7-catalog-api-openapi.yml
- filename: infer-by-flow7-inference-api-openapi.yml
  format: yaml
  label: Infer by Flow7 Inference API
  slug: infer-by-flow7-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infer-by-flow7/openapi/infer-by-flow7-inference-api-openapi.yml
- filename: infer-by-flow7-status-api-openapi.yml
  format: yaml
  label: Infer by Flow7 Status API
  slug: infer-by-flow7-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infer-by-flow7/openapi/infer-by-flow7-status-api-openapi.yml
- filename: infer-by-flow7-generation-api-openapi.yml
  format: yaml
  label: Infer by Flow7 Generation API
  slug: infer-by-flow7-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infer-by-flow7/openapi/infer-by-flow7-generation-api-openapi.yml
- filename: infer-by-flow7-messages-api-openapi.yml
  format: yaml
  label: Infer by Flow7 Messages API
  slug: infer-by-flow7-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infer-by-flow7/openapi/infer-by-flow7-messages-api-openapi.yml
- filename: infer-by-flow7-usage-api-openapi.yml
  format: yaml
  label: Infer by Flow7 Usage API
  slug: infer-by-flow7-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infer-by-flow7/openapi/infer-by-flow7-usage-api-openapi.yml
- filename: infer-by-flow7-chat-completions-api-openapi.yml
  format: yaml
  label: Infer by Flow7 Chat Completions API
  slug: infer-by-flow7-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infer-by-flow7/openapi/infer-by-flow7-chat-completions-api-openapi.yml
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
  domain: flow7.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 00:15:07 2027 GMT
  host: infer.flow7.org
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infer by Flow7 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infer by Flow7, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Infer by Flow7
provider_slug: infer-by-flow7
slug: infer-by-flow7-domain-security
source_filename: infer-by-flow7-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infer.flow7.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:15:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flow7.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infer-by-flow7/security/infer-by-flow7-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI/ML inference
- LLM API gateway
- Responses-compatible API
- Coding-agent tooling
- Developer Tools
- Usage-Based Billing
- Prepaid billing
- Agent-Native
- Agent Skills
- Model Routing
---

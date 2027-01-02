---
api_specs:
- filename: openscale-anthropic-messages-api-openapi.yml
  format: yaml
  label: OpenScale Anthropic Messages API
  slug: openscale-anthropic-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-anthropic-messages-api-openapi.yml
- filename: openscale-batch-api-openapi.yml
  format: yaml
  label: OpenScale Batch API
  slug: openscale-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-batch-api-openapi.yml
- filename: openscale-conversations-api-openapi.yml
  format: yaml
  label: OpenScale Conversations API
  slug: openscale-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-conversations-api-openapi.yml
- filename: openscale-models-api-openapi.yml
  format: yaml
  label: OpenScale Models API
  slug: openscale-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-models-api-openapi.yml
- filename: openscale-prompts-api-openapi.yml
  format: yaml
  label: OpenScale Prompts API
  slug: openscale-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-prompts-api-openapi.yml
- filename: openscale-responses-api-openapi.yml
  format: yaml
  label: OpenScale Responses API
  slug: openscale-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-responses-api-openapi.yml
- filename: openscale-chat-completions-api-openapi.yml
  format: yaml
  label: OpenScale Chat Completions API
  slug: openscale-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openscale.so
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 01:47:12 2027 GMT
  host: openscale.so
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
- cert_expires: Feb 21 10:07:54 2027 GMT
  host: api.openscale.so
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenScale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenScale, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenScale
provider_slug: openscale
slug: openscale-domain-security
source_filename: openscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openscale.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:47:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.openscale.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:07:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openscale.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openscale/security/openscale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Inference
- LLM
- Open Models
- OpenAI-Compatible
- Anthropic Compatible
- Coding Agents
- Batch Processing
---

---
api_specs:
- filename: klu-ai-actions-api-openapi.yml
  format: yaml
  label: Klu Actions API
  slug: klu-ai-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-actions-api-openapi.yml
- filename: klu-ai-apps-api-openapi.yml
  format: yaml
  label: Klu Apps API
  slug: klu-ai-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-apps-api-openapi.yml
- filename: klu-ai-context-api-openapi.yml
  format: yaml
  label: Klu Context API
  slug: klu-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-context-api-openapi.yml
- filename: klu-ai-data-api-openapi.yml
  format: yaml
  label: Klu Data API
  slug: klu-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-data-api-openapi.yml
- filename: klu-ai-feedback-api-openapi.yml
  format: yaml
  label: Klu Feedback API
  slug: klu-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-feedback-api-openapi.yml
- filename: klu-ai-models-api-openapi.yml
  format: yaml
  label: Klu Models API
  slug: klu-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-models-api-openapi.yml
- filename: klu-ai-sessions-api-openapi.yml
  format: yaml
  label: Klu Sessions API
  slug: klu-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-sessions-api-openapi.yml
- filename: klu-ai-workspaces-api-openapi.yml
  format: yaml
  label: Klu Workspaces API
  slug: klu-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klu-ai/openapi/klu-ai-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: klu.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 30 12:04:01 2027 GMT
  host: klu.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 30 12:04:01 2027 GMT
  host: docs.klu.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 30 12:04:01 2027 GMT
  host: api.klu.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Klu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present.'
provider_name: Klu
provider_slug: klu-ai
slug: klu-ai-domain-security
source_filename: klu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: klu.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:04:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.klu.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:04:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.klu.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:04:01 2027 GMT\n  hsts: null\ndomains:\n- domain: klu.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klu-ai/security/klu-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- LLM
- LLM App Platform
- Prompt Engineering
- Evaluation
- Observability
---

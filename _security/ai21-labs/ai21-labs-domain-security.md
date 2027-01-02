---
api_specs:
- filename: ai21-labs-asyncapi.yml
  format: yaml
  label: AI21 Jamba Chat Completions API
  slug: chat-completions
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/ai21-labs/refs/heads/main/asyncapi/ai21-labs-asyncapi.yml
- filename: ai21-labs-library-api-openapi.yml
  format: yaml
  label: AI21 Labs Library API
  slug: ai21-labs-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-library-api-openapi.yml
- filename: ai21-labs-maestro-api-openapi.yml
  format: yaml
  label: AI21 Labs Maestro API
  slug: ai21-labs-maestro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-maestro-api-openapi.yml
- filename: ai21-labs-gateway-api-openapi.yml
  format: yaml
  label: AI21 Labs Gateway API
  slug: ai21-labs-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-gateway-api-openapi.yml
- filename: ai21-labs-harness-api-openapi.yml
  format: yaml
  label: AI21 Labs Harness API
  slug: ai21-labs-harness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-harness-api-openapi.yml
- filename: ai21-labs-jamba-complete-api-openapi.yml
  format: yaml
  label: AI21 Labs Jamba Complete API
  slug: ai21-labs-jamba-complete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-jamba-complete-api-openapi.yml
- filename: ai21-labs-library-management-api-openapi.yml
  format: yaml
  label: AI21 Labs Library management API
  slug: ai21-labs-library-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-library-management-api-openapi.yml
- filename: ai21-labs-rag-engine-api-openapi.yml
  format: yaml
  label: AI21 Labs RAG Engine API
  slug: ai21-labs-rag-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-rag-engine-api-openapi.yml
- filename: ai21-labs-secrets-api-openapi.yml
  format: yaml
  label: AI21 Labs Secrets API
  slug: ai21-labs-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-secrets-api-openapi.yml
- filename: ai21-labs-solutions-api-openapi.yml
  format: yaml
  label: AI21 Labs Solutions API
  slug: ai21-labs-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-solutions-api-openapi.yml
- filename: ai21-labs-solutions-preview-api-openapi.yml
  format: yaml
  label: AI21 Labs Solutions Preview API
  slug: ai21-labs-solutions-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-solutions-preview-api-openapi.yml
- filename: ai21-labs-studio-api-openapi.yml
  format: yaml
  label: AI21 Labs Studio API
  slug: ai21-labs-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-studio-api-openapi.yml
- filename: ai21-labs-tokenwise-api-openapi.yml
  format: yaml
  label: AI21 Labs Tokenwise API
  slug: ai21-labs-tokenwise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-tokenwise-api-openapi.yml
- filename: ai21-labs-website-connector-api-openapi.yml
  format: yaml
  label: AI21 Labs Website Connector API
  slug: ai21-labs-website-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-website-connector-api-openapi.yml
- filename: ai21-labs-chat-completions-api-openapi.yml
  format: yaml
  label: AI21 Labs Chat Completions API
  slug: ai21-labs-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ai21.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Mar  3 17:55:09 2027 GMT
  host: www.ai21.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:32:32 2027 GMT
  host: docs.ai21.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 13:11:26 2027 GMT
  host: api.ai21.com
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
name: AI21 Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI21 Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AI21 Labs
provider_slug: ai21-labs
slug: ai21-labs-domain-security
source_filename: ai21-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ai21.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:55:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.ai21.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:32:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ai21.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:11:26 2027 GMT\n  hsts: null\ndomains:\n- domain: ai21.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n\
  \  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai21-labs/security/ai21-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Foundation Models
- LLM
- Jamba
- Mamba
- RAG
- Agents
- Maestro
- Inference
- Enterprise AI
- Fine-Tuning
---

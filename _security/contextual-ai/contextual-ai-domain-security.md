---
api_specs:
- filename: contextual-ai-agents-api-openapi.yml
  format: yaml
  label: Contextual AI Agents API
  slug: contextual-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-agents-api-openapi.yml
- filename: contextual-ai-datastores-api-openapi.yml
  format: yaml
  label: Contextual AI Datastores API
  slug: contextual-ai-datastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-datastores-api-openapi.yml
- filename: contextual-ai-generate-api-openapi.yml
  format: yaml
  label: Contextual AI Generate API
  slug: contextual-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-generate-api-openapi.yml
- filename: contextual-ai-lmunit-api-openapi.yml
  format: yaml
  label: Contextual AI LMUnit API
  slug: contextual-ai-lmunit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-lmunit-api-openapi.yml
- filename: contextual-ai-parse-api-openapi.yml
  format: yaml
  label: Contextual AI Parse API
  slug: contextual-ai-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-parse-api-openapi.yml
- filename: contextual-ai-rerank-api-openapi.yml
  format: yaml
  label: Contextual AI Rerank API
  slug: contextual-ai-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-rerank-api-openapi.yml
- filename: contextual-ai-users-api-openapi.yml
  format: yaml
  label: Contextual AI Users API
  slug: contextual-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-users-api-openapi.yml
- filename: contextual-ai-agents-id-query-api-openapi.yml
  format: yaml
  label: Contextual AI /agents/{id}/query API
  slug: contextual-ai-agents-id-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-agents-id-query-api-openapi.yml
- filename: contextual-ai-billing-api-openapi.yml
  format: yaml
  label: Contextual AI /billing API
  slug: contextual-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-billing-api-openapi.yml
- filename: contextual-ai-contents-api-openapi.yml
  format: yaml
  label: Contextual AI /contents API
  slug: contextual-ai-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-contents-api-openapi.yml
- filename: contextual-ai-datastores-id-documents-api-openapi.yml
  format: yaml
  label: Contextual AI /datastores/{id}/documents API
  slug: contextual-ai-datastores-id-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-datastores-id-documents-api-openapi.yml
- filename: contextual-ai-extract-api-openapi.yml
  format: yaml
  label: Contextual AI /extract API
  slug: contextual-ai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-extract-api-openapi.yml
- filename: contextual-ai-workspaces-api-openapi.yml
  format: yaml
  label: Contextual AI /workspaces API
  slug: contextual-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-workspaces-api-openapi.yml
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
  domain: contextual.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Mar  8 09:43:17 2027 GMT
  host: contextual.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 19:17:17 2027 GMT
  host: docs.contextual.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 14:56:24 2027 GMT
  host: api.contextual.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Contextual AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contextual AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Contextual AI
provider_slug: contextual-ai
slug: contextual-ai-domain-security
source_filename: contextual-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contextual.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 09:43:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.contextual.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.contextual.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:56:24 2027 GMT\n  hsts: null\ndomains:\n- domain: contextual.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contextual-ai/security/contextual-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- RAG
- LLM
- Grounded Language Model
- Enterprise
- Real-Time
- Foundation Models
---

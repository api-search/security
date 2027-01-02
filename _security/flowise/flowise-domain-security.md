---
api_specs:
- filename: flowise-assistants-api-openapi.yml
  format: yaml
  label: Flowise Assistants API
  slug: flowise-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-assistants-api-openapi.yml
- filename: flowise-attachments-api-openapi.yml
  format: yaml
  label: Flowise Attachments API
  slug: flowise-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-attachments-api-openapi.yml
- filename: flowise-chatflows-api-openapi.yml
  format: yaml
  label: Flowise Chatflows API
  slug: flowise-chatflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-chatflows-api-openapi.yml
- filename: flowise-chatmessage-api-openapi.yml
  format: yaml
  label: Flowise Chatmessage API
  slug: flowise-chatmessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-chatmessage-api-openapi.yml
- filename: flowise-document-store-api-openapi.yml
  format: yaml
  label: Flowise Document Store API
  slug: flowise-document-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-document-store-api-openapi.yml
- filename: flowise-feedback-api-openapi.yml
  format: yaml
  label: Flowise Feedback API
  slug: flowise-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-feedback-api-openapi.yml
- filename: flowise-leads-api-openapi.yml
  format: yaml
  label: Flowise Leads API
  slug: flowise-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-leads-api-openapi.yml
- filename: flowise-ping-api-openapi.yml
  format: yaml
  label: Flowise Ping API
  slug: flowise-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-ping-api-openapi.yml
- filename: flowise-prediction-api-openapi.yml
  format: yaml
  label: Flowise Prediction API
  slug: flowise-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-prediction-api-openapi.yml
- filename: flowise-tools-api-openapi.yml
  format: yaml
  label: Flowise Tools API
  slug: flowise-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-tools-api-openapi.yml
- filename: flowise-upsert-history-api-openapi.yml
  format: yaml
  label: Flowise Upsert History API
  slug: flowise-upsert-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-upsert-history-api-openapi.yml
- filename: flowise-variables-api-openapi.yml
  format: yaml
  label: Flowise Variables API
  slug: flowise-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-variables-api-openapi.yml
- filename: flowise-vector-api-openapi.yml
  format: yaml
  label: Flowise Vector API
  slug: flowise-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowise/openapi/flowise-vector-api-openapi.yml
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
  domain: flowiseai.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: flowiseai.com
  https: false
  https_record:
    present: false
- host: docs.flowiseai.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flowise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flowise, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flowise
provider_slug: flowise
slug: flowise-domain-security
source_filename: flowise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowiseai.com\n  https_record:\n    present: false\n  https: false\n- host: docs.flowiseai.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: flowiseai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowise/security/flowise-domain-security.yml
summary_line: DMARC
tags:
- Agents
- Agent Workflows
- Artificial Intelligence
- LLM
- Low-Code
- Visual Builder
- LangChain
- RAG
- Chatbots
- Open Source
- Node.js
- TypeScript
---

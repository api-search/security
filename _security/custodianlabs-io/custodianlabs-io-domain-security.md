---
api_specs:
- filename: custodianlabs-io-assistants-api-openapi.yml
  format: yaml
  label: Custodian Labs Assistants API
  slug: custodianlabs-io-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-assistants-api-openapi.yml
- filename: custodianlabs-io-chat-api-openapi.yml
  format: yaml
  label: Custodian Labs Chat API
  slug: custodianlabs-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-chat-api-openapi.yml
- filename: custodianlabs-io-collections-api-openapi.yml
  format: yaml
  label: Custodian Labs Collections API
  slug: custodianlabs-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-collections-api-openapi.yml
- filename: custodianlabs-io-credentials-api-openapi.yml
  format: yaml
  label: Custodian Labs Credentials API
  slug: custodianlabs-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-credentials-api-openapi.yml
- filename: custodianlabs-io-custodian-ai-de-identification-api-api-openapi.yml
  format: yaml
  label: Custodian Labs Custodian AI De Identification API
  slug: custodianlabs-io-custodian-ai-de-identification-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-custodian-ai-de-identification-api-api-openapi.yml
- filename: custodianlabs-io-custodian-squads-api-openapi.yml
  format: yaml
  label: Custodian Labs Custodian Squads API
  slug: custodianlabs-io-custodian-squads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-custodian-squads-api-openapi.yml
- filename: custodianlabs-io-de-identification-api-openapi.yml
  format: yaml
  label: Custodian Labs De Identification API
  slug: custodianlabs-io-de-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-de-identification-api-openapi.yml
- filename: custodianlabs-io-deployments-api-openapi.yml
  format: yaml
  label: Custodian Labs Deployments API
  slug: custodianlabs-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-deployments-api-openapi.yml
- filename: custodianlabs-io-flow-builder-api-openapi.yml
  format: yaml
  label: Custodian Labs Flow Builder API
  slug: custodianlabs-io-flow-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-flow-builder-api-openapi.yml
- filename: custodianlabs-io-guards-api-openapi.yml
  format: yaml
  label: Custodian Labs Guards API
  slug: custodianlabs-io-guards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-guards-api-openapi.yml
- filename: custodianlabs-io-masking-api-openapi.yml
  format: yaml
  label: Custodian Labs Masking API
  slug: custodianlabs-io-masking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-masking-api-openapi.yml
- filename: custodianlabs-io-privacy-api-openapi.yml
  format: yaml
  label: Custodian Labs Privacy API
  slug: custodianlabs-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-privacy-api-openapi.yml
- filename: custodianlabs-io-rag-api-openapi.yml
  format: yaml
  label: Custodian Labs Rag API
  slug: custodianlabs-io-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-rag-api-openapi.yml
- filename: custodianlabs-io-security-admin-api-openapi.yml
  format: yaml
  label: Custodian Labs Security Admin API
  slug: custodianlabs-io-security-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-security-admin-api-openapi.yml
- filename: custodianlabs-io-system-api-openapi.yml
  format: yaml
  label: Custodian Labs System API
  slug: custodianlabs-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: custodianlabs.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 09:58:36 2027 GMT
  host: custodianlabs.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Custodian Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Custodian Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Custodian Labs
provider_slug: custodianlabs-io
slug: custodianlabs-io-domain-security
source_filename: custodianlabs-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: custodianlabs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:58:36 2027 GMT\n  hsts: false\ndomains:\n- domain: custodianlabs.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/custodianlabs-io/security/custodianlabs-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Agents
- Artificial Intelligence
- Multi-Agent
- Privacy
- PII
- De-Identification
- RAG
- MCP
- LLM
---

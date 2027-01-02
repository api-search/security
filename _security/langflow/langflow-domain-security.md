---
api_specs:
- filename: langflow-base-api-openapi.yml
  format: yaml
  label: Langflow Base API
  slug: langflow-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-base-api-openapi.yml
- filename: langflow-chat-api-openapi.yml
  format: yaml
  label: Langflow Chat API
  slug: langflow-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-chat-api-openapi.yml
- filename: langflow-files-api-openapi.yml
  format: yaml
  label: Langflow Files API
  slug: langflow-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-files-api-openapi.yml
- filename: langflow-flow-events-api-openapi.yml
  format: yaml
  label: Langflow Flow Events API
  slug: langflow-flow-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-flow-events-api-openapi.yml
- filename: langflow-flows-api-openapi.yml
  format: yaml
  label: Langflow Flows API
  slug: langflow-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-flows-api-openapi.yml
- filename: langflow-health-check-api-openapi.yml
  format: yaml
  label: Langflow Health Check API
  slug: langflow-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-health-check-api-openapi.yml
- filename: langflow-log-api-openapi.yml
  format: yaml
  label: Langflow Log API
  slug: langflow-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-log-api-openapi.yml
- filename: langflow-mcp-api-openapi.yml
  format: yaml
  label: Langflow MCP API
  slug: langflow-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-mcp-api-openapi.yml
- filename: langflow-mcp-projects-api-openapi.yml
  format: yaml
  label: Langflow MCP Projects API
  slug: langflow-mcp-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-mcp-projects-api-openapi.yml
- filename: langflow-monitor-api-openapi.yml
  format: yaml
  label: Langflow Monitor API
  slug: langflow-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-monitor-api-openapi.yml
- filename: langflow-openai-responses-api-api-openapi.yml
  format: yaml
  label: Langflow OpenAI Responses API
  slug: langflow-openai-responses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-openai-responses-api-api-openapi.yml
- filename: langflow-projects-api-openapi.yml
  format: yaml
  label: Langflow Projects API
  slug: langflow-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-projects-api-openapi.yml
- filename: langflow-traces-api-openapi.yml
  format: yaml
  label: Langflow Traces API
  slug: langflow-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-traces-api-openapi.yml
- filename: langflow-users-api-openapi.yml
  format: yaml
  label: Langflow Users API
  slug: langflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-users-api-openapi.yml
- filename: langflow-workflow-api-openapi.yml
  format: yaml
  label: Langflow Workflow API
  slug: langflow-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langflow/openapi/langflow-workflow-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: langflow.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  4 08:28:21 2027 GMT
  host: www.langflow.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 01:41:53 2027 GMT
  host: docs.langflow.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Langflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Langflow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Langflow
provider_slug: langflow
slug: langflow-domain-security
source_filename: langflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.langflow.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 08:28:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: docs.langflow.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 01:41:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: langflow.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/langflow/security/langflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Workflows
- Low-Code
- Visual Builder
- LangChain
- RAG
- MCP
- Open Source
- FastAPI
---

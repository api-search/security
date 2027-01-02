---
api_specs:
- filename: langdock-agent-api-openapi.yml
  format: yaml
  label: Langdock Agent API
  slug: langdock-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-agent-api-openapi.yml
- filename: langdock-agent-build-api-openapi.yml
  format: yaml
  label: Langdock Agent Build API
  slug: langdock-agent-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-agent-build-api-openapi.yml
- filename: langdock-attachments-api-openapi.yml
  format: yaml
  label: Langdock Attachments API
  slug: langdock-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-attachments-api-openapi.yml
- filename: langdock-audit-logs-api-openapi.yml
  format: yaml
  label: Langdock Audit Logs API
  slug: langdock-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-audit-logs-api-openapi.yml
- filename: langdock-embeddings-api-openapi.yml
  format: yaml
  label: Langdock Embeddings API
  slug: langdock-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-embeddings-api-openapi.yml
- filename: langdock-fim-api-openapi.yml
  format: yaml
  label: Langdock Fim API
  slug: langdock-fim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-fim-api-openapi.yml
- filename: langdock-google-api-openapi.yml
  format: yaml
  label: Langdock Google API
  slug: langdock-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-google-api-openapi.yml
- filename: langdock-knowledge-api-openapi.yml
  format: yaml
  label: Langdock Knowledge API
  slug: langdock-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-knowledge-api-openapi.yml
- filename: langdock-messages-api-openapi.yml
  format: yaml
  label: Langdock Messages API
  slug: langdock-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-messages-api-openapi.yml
- filename: langdock-skills-api-openapi.yml
  format: yaml
  label: Langdock Skills API
  slug: langdock-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-skills-api-openapi.yml
- filename: langdock-usage-export-api-openapi.yml
  format: yaml
  label: Langdock Usage Export API
  slug: langdock-usage-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-usage-export-api-openapi.yml
- filename: langdock-user-management-api-openapi.yml
  format: yaml
  label: Langdock User Management API
  slug: langdock-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-user-management-api-openapi.yml
- filename: langdock-images-api-openapi.yml
  format: yaml
  label: Langdock Images API
  slug: langdock-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-images-api-openapi.yml
- filename: langdock-prompts-api-openapi.yml
  format: yaml
  label: Langdock Prompts API
  slug: langdock-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-prompts-api-openapi.yml
- filename: langdock-responses-api-openapi.yml
  format: yaml
  label: Langdock Responses API
  slug: langdock-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-responses-api-openapi.yml
- filename: langdock-scheduled-tasks-api-openapi.yml
  format: yaml
  label: Langdock Scheduled Tasks API
  slug: langdock-scheduled-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-scheduled-tasks-api-openapi.yml
- filename: langdock-workflow-run-export-api-openapi.yml
  format: yaml
  label: Langdock Workflow Run Export API
  slug: langdock-workflow-run-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-workflow-run-export-api-openapi.yml
- filename: langdock-workflows-api-openapi.yml
  format: yaml
  label: Langdock Workflows API
  slug: langdock-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-workflows-api-openapi.yml
- filename: langdock-chat-completions-api-openapi.yml
  format: yaml
  label: Langdock Chat Completions API
  slug: langdock-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@langdock.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: langdock.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - openai
  - zoom
hosts:
- cert_expires: Mar 15 00:25:04 2027 GMT
  host: www.langdock.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 16:24:56 2027 GMT
  host: docs.langdock.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 17:55:58 2027 GMT
  host: api.langdock.com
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
name: Langdock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Langdock, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Langdock
provider_slug: langdock
slug: langdock-domain-security
source_filename: langdock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.langdock.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 00:25:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.langdock.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:24:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.langdock.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:55:58 2027 GMT\n  hsts: null\ndomains:\n- domain: langdock.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@langdock.com\"\n  - 0 issue \"amazon.com\"\n \
  \ - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/langdock/security/langdock-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Enterprise AI
- LLM
- Agents
- MCP
- Workflows
- Knowledge Management
- Germany
- Europe
---

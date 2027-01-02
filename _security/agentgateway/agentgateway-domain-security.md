---
api_specs:
- filename: agentgateway-config-api-openapi.yml
  format: yaml
  label: AgentGateway Config API
  slug: agentgateway-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgateway/openapi/agentgateway-config-api-openapi.yml
- filename: agentgateway-debug-api-openapi.yml
  format: yaml
  label: AgentGateway Debug API
  slug: agentgateway-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgateway/openapi/agentgateway-debug-api-openapi.yml
- filename: agentgateway-lifecycle-api-openapi.yml
  format: yaml
  label: AgentGateway Lifecycle API
  slug: agentgateway-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgateway/openapi/agentgateway-lifecycle-api-openapi.yml
- filename: agentgateway-logging-api-openapi.yml
  format: yaml
  label: AgentGateway Logging API
  slug: agentgateway-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgateway/openapi/agentgateway-logging-api-openapi.yml
- filename: agentgateway-memory-api-openapi.yml
  format: yaml
  label: AgentGateway Memory API
  slug: agentgateway-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgateway/openapi/agentgateway-memory-api-openapi.yml
- filename: agentgateway-profiling-api-openapi.yml
  format: yaml
  label: AgentGateway Profiling API
  slug: agentgateway-profiling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgateway/openapi/agentgateway-profiling-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentgateway.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 05:55:15 2027 GMT
  host: agentgateway.dev
  hsts: false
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
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgentGateway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentGateway, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AgentGateway
provider_slug: agentgateway
slug: agentgateway-domain-security
source_filename: agentgateway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentgateway.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 05:55:15 2027 GMT\n  hsts: false\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: agentgateway.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentgateway/security/agentgateway-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Gateway
- API Gateway
- MCP
- LLM
- A2A
- Open Source
- CNCF
- Observability
- Security
---

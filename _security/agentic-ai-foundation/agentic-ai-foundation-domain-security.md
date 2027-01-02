---
api_specs:
- filename: agentic-ai-foundation-auth-api-openapi.yml
  format: yaml
  label: Agentic AI Foundation Auth API
  slug: agentic-ai-foundation-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-ai-foundation/openapi/agentic-ai-foundation-auth-api-openapi.yml
- filename: agentic-ai-foundation-health-api-openapi.yml
  format: yaml
  label: Agentic AI Foundation Health API
  slug: agentic-ai-foundation-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-ai-foundation/openapi/agentic-ai-foundation-health-api-openapi.yml
- filename: agentic-ai-foundation-ping-api-openapi.yml
  format: yaml
  label: Agentic AI Foundation Ping API
  slug: agentic-ai-foundation-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-ai-foundation/openapi/agentic-ai-foundation-ping-api-openapi.yml
- filename: agentic-ai-foundation-publish-api-openapi.yml
  format: yaml
  label: Agentic AI Foundation Publish API
  slug: agentic-ai-foundation-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-ai-foundation/openapi/agentic-ai-foundation-publish-api-openapi.yml
- filename: agentic-ai-foundation-servers-api-openapi.yml
  format: yaml
  label: Agentic AI Foundation Servers API
  slug: agentic-ai-foundation-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-ai-foundation/openapi/agentic-ai-foundation-servers-api-openapi.yml
- filename: agentic-ai-foundation-validate-api-openapi.yml
  format: yaml
  label: Agentic AI Foundation Validate API
  slug: agentic-ai-foundation-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-ai-foundation/openapi/agentic-ai-foundation-validate-api-openapi.yml
- filename: agentic-ai-foundation-version-api-openapi.yml
  format: yaml
  label: Agentic AI Foundation Version API
  slug: agentic-ai-foundation-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-ai-foundation/openapi/agentic-ai-foundation-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: aaif.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: modelcontextprotocol.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 17:47:30 2027 GMT
  host: aaif.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 00:46:33 2027 GMT
  host: modelcontextprotocol.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 18:40:21 2027 GMT
  host: goose-docs.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agentic AI Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentic AI Foundation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Agentic AI Foundation
provider_slug: agentic-ai-foundation
slug: agentic-ai-foundation-domain-security
source_filename: agentic-ai-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aaif.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:47:30 2027 GMT\n  hsts: false\n- host: modelcontextprotocol.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:46:33 2027 GMT\n  hsts: null\n- host: goose-docs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:40:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: aaif.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: modelcontextprotocol.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentic-ai-foundation/security/agentic-ai-foundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Agents
- Linux Foundation
- Open Source
- Standards
- MCP
- Interoperability
- Agent Protocols
- A2A
- AGENTS.md
- Open Governance
---

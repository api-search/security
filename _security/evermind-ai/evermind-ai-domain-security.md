---
api_specs:
- filename: evermind-ai-health-api-openapi.yml
  format: yaml
  label: EverMind Health API
  slug: evermind-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-health-api-openapi.yml
- filename: evermind-ai-metrics-api-openapi.yml
  format: yaml
  label: EverMind Metrics API
  slug: evermind-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-metrics-api-openapi.yml
- filename: evermind-ai-ome-api-openapi.yml
  format: yaml
  label: EverMind Ome API
  slug: evermind-ai-ome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-ome-api-openapi.yml
- filename: evermind-ai-storage-api-openapi.yml
  format: yaml
  label: EverMind Storage API
  slug: evermind-ai-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-storage-api-openapi.yml
- filename: evermind-ai-tasks-api-openapi.yml
  format: yaml
  label: EverMind Tasks API
  slug: evermind-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-tasks-api-openapi.yml
- filename: evermind-ai-knowledge-api-openapi.yml
  format: yaml
  label: EverMind Knowledge API
  slug: evermind-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-knowledge-api-openapi.yml
- filename: evermind-ai-memory-api-openapi.yml
  format: yaml
  label: EverMind Memory API
  slug: evermind-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-memory-api-openapi.yml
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
  domain: evermind.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: evermind.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EverMind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EverMind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EverMind
provider_slug: evermind-ai
slug: evermind-ai-domain-security
source_filename: evermind-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evermind.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: evermind.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evermind-ai/security/evermind-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Memory
- Long-Term Memory
- MCP
- Open Source
- Knowledge Base
---

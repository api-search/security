---
api_specs:
- filename: agentdisco-io-checks-api-openapi.yml
  format: yaml
  label: Agent Disco Checks API
  slug: agentdisco-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-checks-api-openapi.yml
- filename: agentdisco-io-keys-api-openapi.yml
  format: yaml
  label: Agent Disco Keys API
  slug: agentdisco-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-keys-api-openapi.yml
- filename: agentdisco-io-ops-api-openapi.yml
  format: yaml
  label: Agent Disco Ops API
  slug: agentdisco-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-ops-api-openapi.yml
- filename: agentdisco-io-scans-api-openapi.yml
  format: yaml
  label: Agent Disco Scans API
  slug: agentdisco-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-scans-api-openapi.yml
- filename: agentdisco-io-unlist-api-openapi.yml
  format: yaml
  label: Agent Disco Unlist API
  slug: agentdisco-io-unlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-unlist-api-openapi.yml
- filename: agentdisco-io-webhooks-api-openapi.yml
  format: yaml
  label: Agent Disco Webhooks API
  slug: agentdisco-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-webhooks-api-openapi.yml
- filename: agentdisco-io-websites-api-openapi.yml
  format: yaml
  label: Agent Disco Websites API
  slug: agentdisco-io-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-websites-api-openapi.yml
- filename: agentdisco-io-open-api-api-openapi.yml
  format: yaml
  label: Agent Disco Open API
  slug: agentdisco-io-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdisco-io/openapi/agentdisco-io-open-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentdisco.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 13:29:11 2027 GMT
  host: agentdisco.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agent Disco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Disco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agent Disco
provider_slug: agentdisco-io
slug: agentdisco-io-domain-security
source_filename: agentdisco-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentdisco.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:29:11 2027 GMT\n  hsts: false\ndomains:\n- domain: agentdisco.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentdisco-io/security/agentdisco-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Agents
- Agent Discoverability
- Website Auditing
- Developer Tools
- Webhook
- llms.txt
- A2A
- MCP
- Scanning
---

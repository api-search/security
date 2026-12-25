---
api_specs:
- filename: agent-ready-dev-mcp-api-openapi.yml
  format: yaml
  label: Agent Ready MCP API
  slug: agent-ready-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-mcp-api-openapi.yml
- filename: agent-ready-dev-nlweb-api-openapi.yml
  format: yaml
  label: Agent Ready NL Web API
  slug: agent-ready-dev-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-nlweb-api-openapi.yml
- filename: agent-ready-dev-scans-api-openapi.yml
  format: yaml
  label: Agent Ready Scans API
  slug: agent-ready-dev-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-scans-api-openapi.yml
- filename: agent-ready-dev-x402-api-openapi.yml
  format: yaml
  label: Agent Ready X402 API
  slug: agent-ready-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: agent-ready.dev
    published: true
  dnssec: true
  dnssec_validated: false
  domain: agent-ready.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 00:14:53 2027 GMT
  host: agent-ready.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agent Ready Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Ready, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Agent Ready
provider_slug: agent-ready-dev
slug: agent-ready-dev-domain-security
source_filename: agent-ready-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agent-ready.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 00:14:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agent-ready.dev\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: agent-ready.dev\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/agent-ready-dev/security/agent-ready-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agents
- Agent Readiness
- Website Scanning
- Developer Tools
- MCP
- A2A
- llms.txt
- x402
- NLWeb
- Accessibility
- Agent-Native
- Australia
---

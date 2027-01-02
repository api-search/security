---
api_specs:
- filename: elonsusk-com-a2a-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox A2a API
  slug: elonsusk-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-a2a-api-openapi.yml
- filename: elonsusk-com-a2a-autonomous-trader-agent-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox A2A Autonomous Trader Agent API
  slug: elonsusk-com-a2a-autonomous-trader-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-a2a-autonomous-trader-agent-api-openapi.yml
- filename: elonsusk-com-health-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Health API
  slug: elonsusk-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-health-api-openapi.yml
- filename: elonsusk-com-healthz-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Healthz API
  slug: elonsusk-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-healthz-api-openapi.yml
- filename: elonsusk-com-healthz-earn-superteam-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Healthz.earn.superteam API
  slug: elonsusk-com-healthz-earn-superteam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-healthz-earn-superteam-api-openapi.yml
- filename: elonsusk-com-leads-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Leads API
  slug: elonsusk-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-leads-api-openapi.yml
- filename: elonsusk-com-metrics-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Metrics API
  slug: elonsusk-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-metrics-api-openapi.yml
- filename: elonsusk-com-payments-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Payments API
  slug: elonsusk-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-payments-api-openapi.yml
- filename: elonsusk-com-showcase-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Showcase API
  slug: elonsusk-com-showcase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-showcase-api-openapi.yml
- filename: elonsusk-com-tasks-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Tasks API
  slug: elonsusk-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-tasks-api-openapi.yml
- filename: elonsusk-com-well-known-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox .well Known API
  slug: elonsusk-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-well-known-api-openapi.yml
- filename: elonsusk-com-x402-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox X402 API
  slug: elonsusk-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-x402-api-openapi.yml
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
  domain: elonsusk.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 22:53:40 2027 GMT
  host: a2a.elonsusk.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Artem / A2A Sandbox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artem / A2A Sandbox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Artem / A2A Sandbox
provider_slug: elonsusk-com
slug: elonsusk-com-domain-security
source_filename: elonsusk-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a2a.elonsusk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  9 22:53:40 2027 GMT\n  hsts: null\ndomains:\n- domain: elonsusk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elonsusk-com/security/elonsusk-com-domain-security.yml
summary_line: TLSv1.2
tags:
- Agents
- Agentic Commerce
- A2A
- x402
- Developer Tools
- Blockchain
- Solana
- Ethereum
- Security
- Code Review
- Code Generation
- Agent-Native
---

---
api_specs:
- filename: agentpay-so-acp-api-openapi.yml
  format: yaml
  label: AgentPay Labs ACP API
  slug: agentpay-so-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-acp-api-openapi.yml
- filename: agentpay-so-agentrank-api-openapi.yml
  format: yaml
  label: AgentPay Labs Agent Rank API
  slug: agentpay-so-agentrank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-agentrank-api-openapi.yml
- filename: agentpay-so-agents-api-openapi.yml
  format: yaml
  label: AgentPay Labs Agents API
  slug: agentpay-so-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-agents-api-openapi.yml
- filename: agentpay-so-ap2-api-openapi.yml
  format: yaml
  label: AgentPay Labs AP2 API
  slug: agentpay-so-ap2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-ap2-api-openapi.yml
- filename: agentpay-so-commerce-api-openapi.yml
  format: yaml
  label: AgentPay Labs Commerce API
  slug: agentpay-so-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-commerce-api-openapi.yml
- filename: agentpay-so-escrow-api-openapi.yml
  format: yaml
  label: AgentPay Labs Escrow API
  slug: agentpay-so-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-escrow-api-openapi.yml
- filename: agentpay-so-health-api-openapi.yml
  format: yaml
  label: AgentPay Labs Health API
  slug: agentpay-so-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-health-api-openapi.yml
- filename: agentpay-so-marketplace-api-openapi.yml
  format: yaml
  label: AgentPay Labs Marketplace API
  slug: agentpay-so-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-marketplace-api-openapi.yml
- filename: agentpay-so-merchants-api-openapi.yml
  format: yaml
  label: AgentPay Labs Merchants API
  slug: agentpay-so-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-merchants-api-openapi.yml
- filename: agentpay-so-payments-api-openapi.yml
  format: yaml
  label: AgentPay Labs Payments API
  slug: agentpay-so-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-payments-api-openapi.yml
- filename: agentpay-so-webhooks-api-openapi.yml
  format: yaml
  label: AgentPay Labs Webhooks API
  slug: agentpay-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpay-so/openapi/agentpay-so-webhooks-api-openapi.yml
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
  domain: agentpay.so
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 10:25:50 2027 GMT
  host: agentpay.so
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
- cert_expires: Feb 18 08:18:36 2027 GMT
  host: docs.agentpay.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 05:36:26 2027 GMT
  host: api.agentpay.so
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AgentPay Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentPay Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AgentPay Labs
provider_slug: agentpay-so
slug: agentpay-so-domain-security
source_filename: agentpay-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentpay.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:25:50 2027 GMT\n  hsts: false\n- host: docs.agentpay.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:18:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.agentpay.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:36:26 2027 GMT\n  hsts: false\ndomains:\n- domain: agentpay.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentpay-so/security/agentpay-so-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Research
- Robotics
- Automation
- Platform
---

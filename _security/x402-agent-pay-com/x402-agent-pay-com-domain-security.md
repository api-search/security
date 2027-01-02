---
api_specs:
- filename: x402-agent-pay-com-agentpay-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Agentpay API
  slug: x402-agent-pay-com-agentpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-agentpay-api-openapi.yml
- filename: x402-agent-pay-com-discovery-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Discovery API
  slug: x402-agent-pay-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-discovery-api-openapi.yml
- filename: x402-agent-pay-com-escrow-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Escrow API
  slug: x402-agent-pay-com-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-escrow-api-openapi.yml
- filename: x402-agent-pay-com-facilitator-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Facilitator API
  slug: x402-agent-pay-com-facilitator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-facilitator-api-openapi.yml
- filename: x402-agent-pay-com-partner-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Partner API
  slug: x402-agent-pay-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-partner-api-openapi.yml
- filename: x402-agent-pay-com-registration-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Registration API
  slug: x402-agent-pay-com-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-registration-api-openapi.yml
- filename: x402-agent-pay-com-system-api-openapi.yml
  format: yaml
  label: x402 Agent Pay System API
  slug: x402-agent-pay-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-system-api-openapi.yml
- filename: x402-agent-pay-com-x402-core-api-openapi.yml
  format: yaml
  label: x402 Agent Pay x402 Core API
  slug: x402-agent-pay-com-x402-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-x402-core-api-openapi.yml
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
  domain: x402-agent-pay.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 01:38:12 2027 GMT
  host: x402-agent-pay.com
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
name: x402 Agent Pay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for x402 Agent Pay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: x402 Agent Pay
provider_slug: x402-agent-pay-com
slug: x402-agent-pay-com-domain-security
source_filename: x402-agent-pay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x402-agent-pay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 01:38:12 2027 GMT\n  hsts: false\ndomains:\n- domain: x402-agent-pay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x402-agent-pay-com/security/x402-agent-pay-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Artificial Intelligence
- Agents
- Fintech
- Cryptocurrency
---

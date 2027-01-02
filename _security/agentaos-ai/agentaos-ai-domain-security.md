---
api_specs:
- filename: agentaos-ai-bank-accounts-api-openapi.yml
  format: yaml
  label: AgentaOS Bank Accounts API
  slug: agentaos-ai-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-bank-accounts-api-openapi.yml
- filename: agentaos-ai-businesses-api-openapi.yml
  format: yaml
  label: AgentaOS Businesses API
  slug: agentaos-ai-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-businesses-api-openapi.yml
- filename: agentaos-ai-checkouts-api-openapi.yml
  format: yaml
  label: AgentaOS Checkouts API
  slug: agentaos-ai-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-checkouts-api-openapi.yml
- filename: agentaos-ai-customers-api-openapi.yml
  format: yaml
  label: AgentaOS Customers API
  slug: agentaos-ai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-customers-api-openapi.yml
- filename: agentaos-ai-discount-codes-api-openapi.yml
  format: yaml
  label: AgentaOS Discount Codes API
  slug: agentaos-ai-discount-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-discount-codes-api-openapi.yml
- filename: agentaos-ai-invoices-api-openapi.yml
  format: yaml
  label: AgentaOS Invoices API
  slug: agentaos-ai-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-invoices-api-openapi.yml
- filename: agentaos-ai-payment-links-api-openapi.yml
  format: yaml
  label: AgentaOS Payment Links API
  slug: agentaos-ai-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-payment-links-api-openapi.yml
- filename: agentaos-ai-subscriptions-api-openapi.yml
  format: yaml
  label: AgentaOS Subscriptions API
  slug: agentaos-ai-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-subscriptions-api-openapi.yml
- filename: agentaos-ai-transactions-api-openapi.yml
  format: yaml
  label: AgentaOS Transactions API
  slug: agentaos-ai-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentaos-ai/openapi/agentaos-ai-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentaos.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Jan 24 01:44:38 2027 GMT
  host: agentaos.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 18 18:50:32 2027 GMT
  host: api.agentaos.ai
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgentaOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentaOS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AgentaOS
provider_slug: agentaos-ai
slug: agentaos-ai-domain-security
source_filename: agentaos-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentaos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 01:44:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.agentaos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 18:50:32 2027 GMT\n  hsts: null\ndomains:\n- domain: agentaos.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentaos-ai/security/agentaos-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Billing
- Software-as-a-Service
- Freelancers
- Artificial Intelligence
---

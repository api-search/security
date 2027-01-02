---
api_specs:
- filename: natural-ai-agent-keys-api-openapi.yml
  format: yaml
  label: Natural AI Agent Keys API
  slug: natural-ai-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-agent-keys-api-openapi.yml
- filename: natural-ai-agents-api-openapi.yml
  format: yaml
  label: Natural AI Agents API
  slug: natural-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-agents-api-openapi.yml
- filename: natural-ai-api-keys-api-openapi.yml
  format: yaml
  label: Natural AI API Keys API
  slug: natural-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-api-keys-api-openapi.yml
- filename: natural-ai-approvals-api-openapi.yml
  format: yaml
  label: Natural AI Approvals API
  slug: natural-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-approvals-api-openapi.yml
- filename: natural-ai-customers-api-openapi.yml
  format: yaml
  label: Natural AI Customers API
  slug: natural-ai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-customers-api-openapi.yml
- filename: natural-ai-events-api-openapi.yml
  format: yaml
  label: Natural AI Events API
  slug: natural-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-events-api-openapi.yml
- filename: natural-ai-external-accounts-api-openapi.yml
  format: yaml
  label: Natural AI External Accounts API
  slug: natural-ai-external-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-external-accounts-api-openapi.yml
- filename: natural-ai-invitations-api-openapi.yml
  format: yaml
  label: Natural AI Invitations API
  slug: natural-ai-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-invitations-api-openapi.yml
- filename: natural-ai-parties-api-openapi.yml
  format: yaml
  label: Natural AI Parties API
  slug: natural-ai-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-parties-api-openapi.yml
- filename: natural-ai-payments-api-openapi.yml
  format: yaml
  label: Natural AI Payments API
  slug: natural-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-payments-api-openapi.yml
- filename: natural-ai-transactions-api-openapi.yml
  format: yaml
  label: Natural AI Transactions API
  slug: natural-ai-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-transactions-api-openapi.yml
- filename: natural-ai-transfers-api-openapi.yml
  format: yaml
  label: Natural AI Transfers API
  slug: natural-ai-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-transfers-api-openapi.yml
- filename: natural-ai-wallets-api-openapi.yml
  format: yaml
  label: Natural AI Wallets API
  slug: natural-ai-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-wallets-api-openapi.yml
- filename: natural-ai-webhooks-api-openapi.yml
  format: yaml
  label: Natural AI Webhooks API
  slug: natural-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-webhooks-api-openapi.yml
- filename: natural-ai-payment-requests-api-openapi.yml
  format: yaml
  label: Natural AI Payment Requests API
  slug: natural-ai-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-payment-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: natural.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
hosts:
- cert_expires: Feb  7 16:30:47 2027 GMT
  host: www.natural.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 13:27:56 2027 GMT
  host: docs.natural.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.natural.com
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
name: Natural AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Natural AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Natural AI
provider_slug: natural-ai
slug: natural-ai-domain-security
source_filename: natural-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.natural.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:30:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.natural.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:27:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.natural.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: natural.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/natural-ai/security/natural-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Payments
- Agents
- Fintech
- Money Movement
- Wallets
- Agentic Payments
- MCP
---

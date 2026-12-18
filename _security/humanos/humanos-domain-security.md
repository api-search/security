---
api_specs:
- filename: humanos-actions-api-openapi.yml
  format: yaml
  label: Humanos Actions API
  slug: humanos-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-actions-api-openapi.yml
- filename: humanos-agents-api-openapi.yml
  format: yaml
  label: Humanos Agents API
  slug: humanos-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-agents-api-openapi.yml
- filename: humanos-approval-api-openapi.yml
  format: yaml
  label: Humanos Approval API
  slug: humanos-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-approval-api-openapi.yml
- filename: humanos-audit-trail-api-openapi.yml
  format: yaml
  label: Humanos Audit trail API
  slug: humanos-audit-trail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-audit-trail-api-openapi.yml
- filename: humanos-call-proof-api-openapi.yml
  format: yaml
  label: Humanos Call proof API
  slug: humanos-call-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-call-proof-api-openapi.yml
- filename: humanos-credentials-api-openapi.yml
  format: yaml
  label: Humanos Credentials API
  slug: humanos-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-credentials-api-openapi.yml
- filename: humanos-did-api-openapi.yml
  format: yaml
  label: Humanos DID API
  slug: humanos-did-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-did-api-openapi.yml
- filename: humanos-intelligence-api-openapi.yml
  format: yaml
  label: Humanos Intelligence API
  slug: humanos-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-intelligence-api-openapi.yml
- filename: humanos-requests-api-openapi.yml
  format: yaml
  label: Humanos Requests API
  slug: humanos-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-requests-api-openapi.yml
- filename: humanos-resource-api-openapi.yml
  format: yaml
  label: Humanos Resource API
  slug: humanos-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-resource-api-openapi.yml
- filename: humanos-user-api-openapi.yml
  format: yaml
  label: Humanos User API
  slug: humanos-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-user-api-openapi.yml
- filename: humanos-webhooks-api-openapi.yml
  format: yaml
  label: Humanos Webhooks API
  slug: humanos-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: humanos.tech
  spf: true
hosts:
- cert_expires: Feb 28 18:34:29 2027 GMT
  host: www.humanos.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Humanos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humanos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Humanos
provider_slug: humanos
slug: humanos-domain-security
source_filename: humanos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.humanos.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:34:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: humanos.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humanos/security/humanos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Risk Management
- Agent Governance
- Insurance
- Fintech
- Verifiable Credentials
---

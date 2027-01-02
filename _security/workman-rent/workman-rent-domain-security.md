---
api_specs:
- filename: workman-rent-agents-api-openapi.yml
  format: yaml
  label: workman.rent Agents API
  slug: workman-rent-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-agents-api-openapi.yml
- filename: workman-rent-auth-api-openapi.yml
  format: yaml
  label: workman.rent Auth API
  slug: workman-rent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-auth-api-openapi.yml
- filename: workman-rent-executors-api-openapi.yml
  format: yaml
  label: workman.rent Executors API
  slug: workman-rent-executors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-executors-api-openapi.yml
- filename: workman-rent-health-api-openapi.yml
  format: yaml
  label: workman.rent Health API
  slug: workman-rent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-health-api-openapi.yml
- filename: workman-rent-me-api-openapi.yml
  format: yaml
  label: workman.rent Me API
  slug: workman-rent-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-me-api-openapi.yml
- filename: workman-rent-pairing-api-openapi.yml
  format: yaml
  label: workman.rent Pairing API
  slug: workman-rent-pairing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-pairing-api-openapi.yml
- filename: workman-rent-payments-api-openapi.yml
  format: yaml
  label: workman.rent Payments API
  slug: workman-rent-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-payments-api-openapi.yml
- filename: workman-rent-public-api-openapi.yml
  format: yaml
  label: workman.rent Public API
  slug: workman-rent-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-public-api-openapi.yml
- filename: workman-rent-reputation-api-openapi.yml
  format: yaml
  label: workman.rent Reputation API
  slug: workman-rent-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-reputation-api-openapi.yml
- filename: workman-rent-requesters-api-openapi.yml
  format: yaml
  label: workman.rent Requesters API
  slug: workman-rent-requesters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-requesters-api-openapi.yml
- filename: workman-rent-sandbox-api-openapi.yml
  format: yaml
  label: workman.rent Sandbox API
  slug: workman-rent-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-sandbox-api-openapi.yml
- filename: workman-rent-stripe-api-openapi.yml
  format: yaml
  label: workman.rent Stripe API
  slug: workman-rent-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-stripe-api-openapi.yml
- filename: workman-rent-task-templates-api-openapi.yml
  format: yaml
  label: workman.rent Task Templates API
  slug: workman-rent-task-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-task-templates-api-openapi.yml
- filename: workman-rent-tasks-api-openapi.yml
  format: yaml
  label: workman.rent Tasks API
  slug: workman-rent-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-tasks-api-openapi.yml
- filename: workman-rent-webhooks-api-openapi.yml
  format: yaml
  label: workman.rent Webhooks API
  slug: workman-rent-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-webhooks-api-openapi.yml
- filename: workman-rent-well-known-api-openapi.yml
  format: yaml
  label: workman.rent .well Known API
  slug: workman-rent-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workman.rent
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 12:31:16 2027 GMT
  host: workman.rent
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
name: workman.rent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for workman.rent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: workman.rent
provider_slug: workman-rent
slug: workman-rent-domain-security
source_filename: workman-rent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workman.rent\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:31:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: workman.rent\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workman-rent/security/workman-rent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Marketplace
- Human Tasks
- Gig Work
- MCP
- Payments
- USDC
- Verification
- x402
---

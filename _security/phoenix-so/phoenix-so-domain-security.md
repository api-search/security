---
api_specs:
- filename: phoenix-so-agents-models-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Agents & models API
  slug: phoenix-so-agents-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-agents-models-api-openapi.yml
- filename: phoenix-so-api-keys-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. API keys API
  slug: phoenix-so-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-api-keys-api-openapi.yml
- filename: phoenix-so-attachments-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Attachments API
  slug: phoenix-so-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-attachments-api-openapi.yml
- filename: phoenix-so-billing-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Billing API
  slug: phoenix-so-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-billing-api-openapi.yml
- filename: phoenix-so-devices-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Devices API
  slug: phoenix-so-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-devices-api-openapi.yml
- filename: phoenix-so-events-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Events API
  slug: phoenix-so-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-events-api-openapi.yml
- filename: phoenix-so-github-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. GitHub API
  slug: phoenix-so-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-github-api-openapi.yml
- filename: phoenix-so-messages-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Messages API
  slug: phoenix-so-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-messages-api-openapi.yml
- filename: phoenix-so-orgs-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Orgs API
  slug: phoenix-so-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-orgs-api-openapi.yml
- filename: phoenix-so-projects-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Projects API
  slug: phoenix-so-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-projects-api-openapi.yml
- filename: phoenix-so-results-artifacts-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Results & artifacts API
  slug: phoenix-so-results-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-results-artifacts-api-openapi.yml
- filename: phoenix-so-saved-agents-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Saved agents API
  slug: phoenix-so-saved-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-saved-agents-api-openapi.yml
- filename: phoenix-so-secrets-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Secrets API
  slug: phoenix-so-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-secrets-api-openapi.yml
- filename: phoenix-so-sessions-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Sessions API
  slug: phoenix-so-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-sessions-api-openapi.yml
- filename: phoenix-so-webhooks-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Webhooks API
  slug: phoenix-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phoenix.so
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 12:59:04 2027 GMT
  host: phoenix.so
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Phoenix Horizon, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phoenix Horizon, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Phoenix Horizon, Inc.
provider_slug: phoenix-so
slug: phoenix-so-domain-security
source_filename: phoenix-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phoenix.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:59:04 2027 GMT\n  hsts: false\ndomains:\n- domain: phoenix.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phoenix-so/security/phoenix-so-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI
- Platform
- Agentic
- Governance
- Startup
---

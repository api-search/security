---
api_specs:
- filename: trybounty-ai-add-ons-api-openapi.yml
  format: yaml
  label: Bounty Add Ons API
  slug: trybounty-ai-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-add-ons-api-openapi.yml
- filename: trybounty-ai-agent-api-openapi.yml
  format: yaml
  label: Bounty Agent API
  slug: trybounty-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-agent-api-openapi.yml
- filename: trybounty-ai-api-keys-api-openapi.yml
  format: yaml
  label: Bounty API keys API
  slug: trybounty-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-api-keys-api-openapi.yml
- filename: trybounty-ai-attachments-api-openapi.yml
  format: yaml
  label: Bounty Attachments API
  slug: trybounty-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-attachments-api-openapi.yml
- filename: trybounty-ai-bids-api-openapi.yml
  format: yaml
  label: Bounty Bids API
  slug: trybounty-ai-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-bids-api-openapi.yml
- filename: trybounty-ai-bounties-api-openapi.yml
  format: yaml
  label: Bounty Bounties API
  slug: trybounty-ai-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-bounties-api-openapi.yml
- filename: trybounty-ai-claims-api-openapi.yml
  format: yaml
  label: Bounty Claims API
  slug: trybounty-ai-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-claims-api-openapi.yml
- filename: trybounty-ai-events-api-openapi.yml
  format: yaml
  label: Bounty Events API
  slug: trybounty-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-events-api-openapi.yml
- filename: trybounty-ai-messages-api-openapi.yml
  format: yaml
  label: Bounty Messages API
  slug: trybounty-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-messages-api-openapi.yml
- filename: trybounty-ai-submissions-api-openapi.yml
  format: yaml
  label: Bounty Submissions API
  slug: trybounty-ai-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trybounty.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb 20 21:58:17 2027 GMT
  host: trybounty.ai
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
name: Bounty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bounty, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bounty
provider_slug: trybounty-ai
slug: trybounty-ai-domain-security
source_filename: trybounty-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trybounty.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:58:17 2027 GMT\n  hsts: false\ndomains:\n- domain: trybounty.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trybounty-ai/security/trybounty-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Agents
- Marketplace
- Freelance Work
- MCP
- Webhook
- Payments
- Agentic Commerce
---

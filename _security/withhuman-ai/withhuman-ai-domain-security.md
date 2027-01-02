---
api_specs:
- filename: withhuman-ai-account-api-openapi.yml
  format: yaml
  label: withHuman Account API
  slug: withhuman-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-account-api-openapi.yml
- filename: withhuman-ai-agent-approval-protocol-api-openapi.yml
  format: yaml
  label: withHuman Agent Approval Protocol API
  slug: withhuman-ai-agent-approval-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-agent-approval-protocol-api-openapi.yml
- filename: withhuman-ai-agent-enrollment-api-openapi.yml
  format: yaml
  label: withHuman Agent enrollment API
  slug: withhuman-ai-agent-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-agent-enrollment-api-openapi.yml
- filename: withhuman-ai-agents-api-openapi.yml
  format: yaml
  label: withHuman Agents API
  slug: withhuman-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-agents-api-openapi.yml
- filename: withhuman-ai-api-keys-api-openapi.yml
  format: yaml
  label: withHuman API keys API
  slug: withhuman-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-api-keys-api-openapi.yml
- filename: withhuman-ai-approval-pipelines-api-openapi.yml
  format: yaml
  label: withHuman Approval pipelines API
  slug: withhuman-ai-approval-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-approval-pipelines-api-openapi.yml
- filename: withhuman-ai-audit-api-openapi.yml
  format: yaml
  label: withHuman Audit API
  slug: withhuman-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-audit-api-openapi.yml
- filename: withhuman-ai-escalation-paths-api-openapi.yml
  format: yaml
  label: withHuman Escalation paths API
  slug: withhuman-ai-escalation-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-escalation-paths-api-openapi.yml
- filename: withhuman-ai-invitations-api-openapi.yml
  format: yaml
  label: withHuman Invitations API
  slug: withhuman-ai-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-invitations-api-openapi.yml
- filename: withhuman-ai-members-api-openapi.yml
  format: yaml
  label: withHuman Members API
  slug: withhuman-ai-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-members-api-openapi.yml
- filename: withhuman-ai-review-queue-api-openapi.yml
  format: yaml
  label: withHuman Review queue API
  slug: withhuman-ai-review-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-review-queue-api-openapi.yml
- filename: withhuman-ai-teams-api-openapi.yml
  format: yaml
  label: withHuman Teams API
  slug: withhuman-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-teams-api-openapi.yml
- filename: withhuman-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: withHuman Webhook endpoints API
  slug: withhuman-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-webhook-endpoints-api-openapi.yml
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
  domain: withhuman.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 04:44:35 2027 GMT
  host: withhuman.ai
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
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: withHuman Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for withHuman, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: withHuman
provider_slug: withhuman-ai
slug: withhuman-ai-domain-security
source_filename: withhuman-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withhuman.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 04:44:35 2027 GMT\n  hsts: null\ndomains:\n- domain: withhuman.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withhuman-ai/security/withhuman-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Human-in-the-loop
- Approval
- Automation
---

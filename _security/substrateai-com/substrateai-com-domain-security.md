---
api_specs:
- filename: substrateai-com-eligibility-checks-api-openapi.yml
  format: yaml
  label: Substrate AI Eligibility Checks API
  slug: substrateai-com-eligibility-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-eligibility-checks-api-openapi.yml
- filename: substrateai-com-encounters-api-openapi.yml
  format: yaml
  label: Substrate AI Encounters API
  slug: substrateai-com-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-encounters-api-openapi.yml
- filename: substrateai-com-prescreens-api-openapi.yml
  format: yaml
  label: Substrate AI Prescreens API
  slug: substrateai-com-prescreens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-prescreens-api-openapi.yml
- filename: substrateai-com-webhook-settings-api-openapi.yml
  format: yaml
  label: Substrate AI Webhook Settings API
  slug: substrateai-com-webhook-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-webhook-settings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: substrateai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 15:22:31 2027 GMT
  host: substrateai.com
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
name: Substrate AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Substrate AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Substrate AI
provider_slug: substrateai-com
slug: substrateai-com-domain-security
source_filename: substrateai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: substrateai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:22:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: substrateai.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/substrateai-com/security/substrateai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Revenue Cycle Management
- Claims
- Eligibility
- Payers
- MCP
- A2A
- Agent-Native
- AI Agents
- Webhook
---

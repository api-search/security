---
api_specs:
- filename: kadmo-ai-account-api-openapi.yml
  format: yaml
  label: Kadmo Account API
  slug: kadmo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-account-api-openapi.yml
- filename: kadmo-ai-catalog-api-openapi.yml
  format: yaml
  label: Kadmo Catalog API
  slug: kadmo-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-catalog-api-openapi.yml
- filename: kadmo-ai-jobs-api-openapi.yml
  format: yaml
  label: Kadmo Jobs API
  slug: kadmo-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-jobs-api-openapi.yml
- filename: kadmo-ai-tasks-api-openapi.yml
  format: yaml
  label: Kadmo Tasks API
  slug: kadmo-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-tasks-api-openapi.yml
- filename: kadmo-ai-webhooks-api-openapi.yml
  format: yaml
  label: Kadmo Webhooks API
  slug: kadmo-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kadmo.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: kadmo.ai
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
name: Kadmo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kadmo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kadmo
provider_slug: kadmo-ai
slug: kadmo-ai-domain-security
source_filename: kadmo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kadmo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kadmo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kadmo-ai/security/kadmo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- AI Coding Agents
- Developer Tools
- MCP
- Automation
- Workflows
- Webhook
---

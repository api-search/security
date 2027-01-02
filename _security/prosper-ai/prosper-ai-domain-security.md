---
api_specs:
- filename: prosper-ai-api-keys-api-openapi.yml
  format: yaml
  label: Prosper AI API Keys API
  slug: prosper-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-api-keys-api-openapi.yml
- filename: prosper-ai-call-logs-api-openapi.yml
  format: yaml
  label: Prosper AI Call Logs API
  slug: prosper-ai-call-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-call-logs-api-openapi.yml
- filename: prosper-ai-campaigns-api-openapi.yml
  format: yaml
  label: Prosper AI Campaigns API
  slug: prosper-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-campaigns-api-openapi.yml
- filename: prosper-ai-live-calls-api-openapi.yml
  format: yaml
  label: Prosper AI Live Calls API
  slug: prosper-ai-live-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-live-calls-api-openapi.yml
- filename: prosper-ai-status-api-openapi.yml
  format: yaml
  label: Prosper AI Status API
  slug: prosper-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-status-api-openapi.yml
- filename: prosper-ai-targets-api-openapi.yml
  format: yaml
  label: Prosper AI Targets API
  slug: prosper-ai-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-targets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: getprosperapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 00:35:01 2027 GMT
  host: docs.getprosperapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 00:35:01 2027 GMT
  host: voice.getprosperapp.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Prosper AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prosper AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Prosper AI
provider_slug: prosper-ai
slug: prosper-ai-domain-security
source_filename: prosper-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.getprosperapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 00:35:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: voice.getprosperapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 00:35:01 2027 GMT\n  hsts: null\ndomains:\n- domain: getprosperapp.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prosper-ai/security/prosper-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Voice AI
- Revenue Cycle Management
- Patient Access
- EHR Integration
- AI Agents
- MCP
---

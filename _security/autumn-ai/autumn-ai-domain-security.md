---
api_specs:
- filename: autumn-ai-credits-api-openapi.yml
  format: yaml
  label: Autumn AI Credits API
  slug: autumn-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-credits-api-openapi.yml
- filename: autumn-ai-outputs-api-openapi.yml
  format: yaml
  label: Autumn AI Outputs API
  slug: autumn-ai-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-outputs-api-openapi.yml
- filename: autumn-ai-tasks-api-openapi.yml
  format: yaml
  label: Autumn AI Tasks API
  slug: autumn-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-tasks-api-openapi.yml
- filename: autumn-ai-team-api-openapi.yml
  format: yaml
  label: Autumn AI Team API
  slug: autumn-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-team-api-openapi.yml
- filename: autumn-ai-uploads-api-openapi.yml
  format: yaml
  label: Autumn AI Uploads API
  slug: autumn-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-uploads-api-openapi.yml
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
  domain: autumn.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 17:56:29 2027 GMT
  host: www.autumn.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 17:53:50 2027 GMT
  host: api.autumn.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Autumn AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autumn AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Autumn AI
provider_slug: autumn-ai
slug: autumn-ai-domain-security
source_filename: autumn-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.autumn.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:56:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.autumn.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:53:50 2027 GMT\n  hsts: null\ndomains:\n- domain: autumn.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autumn-ai/security/autumn-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- People Search
- Company Data
- Data Enrichment
- Research Agents
- Sales Prospecting
- Artificial Intelligence
- MCP
---

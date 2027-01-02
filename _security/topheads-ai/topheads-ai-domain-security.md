---
api_specs:
- filename: topheads-ai-candidates-api-openapi.yml
  format: yaml
  label: TOPHEADS Candidates API
  slug: topheads-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-candidates-api-openapi.yml
- filename: topheads-ai-health-api-openapi.yml
  format: yaml
  label: TOPHEADS Health API
  slug: topheads-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-health-api-openapi.yml
- filename: topheads-ai-intro-requests-api-openapi.yml
  format: yaml
  label: TOPHEADS Intro Requests API
  slug: topheads-ai-intro-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-intro-requests-api-openapi.yml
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
  domain: topheads.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 21 16:14:03 2027 GMT
  host: topheads.ai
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
name: TOPHEADS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TOPHEADS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: TOPHEADS
provider_slug: topheads-ai
slug: topheads-ai-domain-security
source_filename: topheads-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: topheads.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 16:14:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: topheads.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/topheads-ai/security/topheads-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Executive Search
- Recruiting
- Talent Marketplace
- Careers
- Human Resources
- MCP
- AI Agents
---

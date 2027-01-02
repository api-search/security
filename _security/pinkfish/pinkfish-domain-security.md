---
api_specs:
- filename: pinkfish-runs-api-openapi.yml
  format: yaml
  label: Pinkfish Runs API
  slug: pinkfish-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkfish/openapi/pinkfish-runs-api-openapi.yml
- filename: pinkfish-triggers-api-openapi.yml
  format: yaml
  label: Pinkfish Triggers API
  slug: pinkfish-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkfish/openapi/pinkfish-triggers-api-openapi.yml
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
  domain: pinkfish.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - zoom
hosts:
- cert_expires: Mar  8 07:11:43 2027 GMT
  host: pinkfish.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 12:39:52 2027 GMT
  host: docs.pinkfish.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 00:04:17 2027 GMT
  host: triggers.app.pinkfish.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pinkfish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinkfish, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pinkfish
provider_slug: pinkfish
slug: pinkfish-domain-security
source_filename: pinkfish-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinkfish.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:11:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.pinkfish.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:39:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: triggers.app.pinkfish.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 00:04:17 2027 GMT\n  hsts: null\ndomains:\n- domain: pinkfish.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinkfish/security/pinkfish-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agentic Workflows
- Automation
- Orchestration
- MCP
- Integration
- Enterprise
- No-Code
---

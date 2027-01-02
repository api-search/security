---
api_specs:
- filename: tablecharts-co-openapi-generated.yml
  format: yaml
  label: TableCharts Agent API
  slug: tablecharts-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecharts-co/openapi/_ae-authored/tablecharts-co-openapi-generated.yml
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
  domain: tablecharts.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 09:03:58 2027 GMT
  host: tablecharts.co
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
name: TableCharts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TableCharts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TableCharts
provider_slug: tablecharts-co
slug: tablecharts-co-domain-security
source_filename: tablecharts-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tablecharts.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:03:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tablecharts.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tablecharts-co/security/tablecharts-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Charts
- Data Visualization
- Dashboards
- AI Agents
- MCP
- A2A
- x402
- Embed
---

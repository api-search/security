---
api_specs:
- filename: adsandagents-com-agents-json-api-openapi.yml
  format: yaml
  label: Ads & Agents Agents.json API
  slug: adsandagents-com-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-agents-json-api-openapi.yml
- filename: adsandagents-com-fit-check-api-openapi.yml
  format: yaml
  label: Ads & Agents Fit Check API
  slug: adsandagents-com-fit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-fit-check-api-openapi.yml
- filename: adsandagents-com-mcp-api-openapi.yml
  format: yaml
  label: Ads & Agents MCP API
  slug: adsandagents-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-mcp-api-openapi.yml
- filename: adsandagents-com-well-known-api-openapi.yml
  format: yaml
  label: Ads & Agents .well Known API
  slug: adsandagents-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adsandagents.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 05:32:24 2027 GMT
  host: adsandagents.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ads & Agents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ads & Agents, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ads & Agents
provider_slug: adsandagents-com
slug: adsandagents-com-domain-security
source_filename: adsandagents-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adsandagents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 05:32:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: adsandagents.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adsandagents-com/security/adsandagents-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Advertising
- AI Agents
- MCP
- A2A
- United Kingdom
---

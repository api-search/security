---
api_specs:
- filename: eurocomply-app-mcp-tools.json
  format: json
  label: EuroComply MCP API
  slug: eurocomply-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurocomply-app/openapi/eurocomply-app-mcp-tools.json
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "0"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: eurocomply.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: eurocomply.app
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EuroComply Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EuroComply, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: EuroComply
provider_slug: eurocomply-app
slug: eurocomply-app-domain-security
source_filename: eurocomply-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eurocomply.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: eurocomply.app\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"0\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eurocomply-app/security/eurocomply-app-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- AI Act
- GDPR
- NIS2
- DORA
- RegTech
---

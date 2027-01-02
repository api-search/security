---
api_specs:
- filename: rsperformance-online-search-api-openapi.yml
  format: yaml
  label: RS Performance Search API
  slug: rsperformance-online-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsperformance-online/openapi/rsperformance-online-search-api-openapi.yml
- filename: rsperformance-online-well-known-api-openapi.yml
  format: yaml
  label: RS Performance .well Known API
  slug: rsperformance-online-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsperformance-online/openapi/rsperformance-online-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rsperformance.online
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rs3d.pl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: rsperformance.online
  https: false
  https_record:
    present: false
- host: mcp.rs3d.pl
  https: false
  https_record:
    present: false
- host: ai.rsperformance.online
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RS Performance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RS Performance, probed live across 3 host(s) and 2 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RS Performance
provider_slug: rsperformance-online
slug: rsperformance-online-domain-security
source_filename: rsperformance-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rsperformance.online\n  https_record:\n    present: false\n  https: false\n- host: mcp.rs3d.pl\n  https_record:\n    present: false\n  https: false\n- host: ai.rsperformance.online\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rsperformance.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rs3d.pl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rsperformance-online/security/rsperformance-online-domain-security.yml
summary_line: DMARC
tags:
- Automotive
- Auto Repair
- Vehicle Diagnostics
- OBD-II
- Fault Codes
- Knowledge Base
- Semantic Search
- A2A
- MCP
- Agent-Native
- Local Business
- Poland
---

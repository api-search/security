---
api_specs:
- filename: foundry-mcp-com-public-api-openapi.yml
  format: yaml
  label: foundry-mcp-com Public API
  slug: foundry-mcp-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundry-mcp-com/openapi/foundry-mcp-com-public-api-openapi.yml
- filename: foundry-mcp-com-tier-adventurer-api-openapi.yml
  format: yaml
  label: foundry-mcp-com Tier Adventurer API
  slug: foundry-mcp-com-tier-adventurer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundry-mcp-com/openapi/foundry-mcp-com-tier-adventurer-api-openapi.yml
- filename: foundry-mcp-com-tier-dm-api-openapi.yml
  format: yaml
  label: foundry-mcp-com Tier Dm API
  slug: foundry-mcp-com-tier-dm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundry-mcp-com/openapi/foundry-mcp-com-tier-dm-api-openapi.yml
- filename: foundry-mcp-com-tier-free-api-openapi.yml
  format: yaml
  label: foundry-mcp-com Tier Free API
  slug: foundry-mcp-com-tier-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundry-mcp-com/openapi/foundry-mcp-com-tier-free-api-openapi.yml
- filename: foundry-mcp-com-tier-guest-api-openapi.yml
  format: yaml
  label: foundry-mcp-com Tier Guest API
  slug: foundry-mcp-com-tier-guest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundry-mcp-com/openapi/foundry-mcp-com-tier-guest-api-openapi.yml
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
  domain: foundry-mcp.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 10:07:20 2027 GMT
  host: foundry-mcp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 09:13:41 2027 GMT
  host: api.foundry-mcp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: foundry-mcp-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for foundry-mcp-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: foundry-mcp-com
provider_slug: foundry-mcp-com
slug: foundry-mcp-com-domain-security
source_filename: foundry-mcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foundry-mcp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:07:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.foundry-mcp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 09:13:41 2027 GMT\n  hsts: null\ndomains:\n- domain: foundry-mcp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foundry-mcp-com/security/foundry-mcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- FoundryVTT
- MCP
- Artificial Intelligence
- Gaming
- Automation
---

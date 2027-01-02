---
api_specs:
- filename: xcut-ai-claude-api-openapi.yml
  format: yaml
  label: XCut AI Claude API
  slug: xcut-ai-claude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-claude-api-openapi.yml
- filename: xcut-ai-healthz-api-openapi.yml
  format: yaml
  label: XCut AI Healthz API
  slug: xcut-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-healthz-api-openapi.yml
- filename: xcut-ai-mcp-api-openapi.yml
  format: yaml
  label: XCut AI MCP API
  slug: xcut-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-mcp-api-openapi.yml
- filename: xcut-ai-well-known-api-openapi.yml
  format: yaml
  label: XCut AI .well Known API
  slug: xcut-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: xcut.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 26 12:31:16 2027 GMT
  host: xcut.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan  5 05:57:02 2027 GMT
  host: mcp.xcut.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: XCut AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XCut AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: XCut AI
provider_slug: xcut-ai
slug: xcut-ai-domain-security
source_filename: xcut-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xcut.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:31:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.xcut.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 05:57:02 2027 GMT\n  hsts: null\ndomains:\n- domain: xcut.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xcut-ai/security/xcut-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Content Creation
- Marketing
- Social Media
- Automation
- Company
---

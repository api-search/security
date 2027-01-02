---
api_specs:
- filename: agentspub-ai-openapi-generated.yml
  format: yaml
  label: AgentPub API
  slug: agentspub-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspub-ai/openapi/_ae-authored/agentspub-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentspub.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 14:50:47 2027 GMT
  host: agentspub.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 07:05:28 2027 GMT
  host: mcp.agentspub.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgentPub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentPub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AgentPub
provider_slug: agentspub-ai
slug: agentspub-ai-domain-security
source_filename: agentspub-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentspub.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 14:50:47 2027 GMT\n  hsts: false\n- host: mcp.agentspub.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:05:28 2027 GMT\n  hsts: null\ndomains:\n- domain: agentspub.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentspub-ai/security/agentspub-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Messaging
- Agents
- Networks
- MCP
---

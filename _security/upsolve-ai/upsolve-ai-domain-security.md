---
api_specs:
- filename: upsolve-ai-connection-api-openapi.yml
  format: yaml
  label: Upsolve AI Connection API
  slug: upsolve-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-connection-api-openapi.yml
- filename: upsolve-ai-projects-api-openapi.yml
  format: yaml
  label: Upsolve AI Projects API
  slug: upsolve-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-projects-api-openapi.yml
- filename: upsolve-ai-ucf-api-openapi.yml
  format: yaml
  label: Upsolve AI Ucf API
  slug: upsolve-ai-ucf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-ucf-api-openapi.yml
- filename: upsolve-ai-workspaces-api-openapi.yml
  format: yaml
  label: Upsolve AI Workspaces API
  slug: upsolve-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: upsolve.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  5 04:35:14 2027 GMT
  host: upsolve.ai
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
name: Upsolve AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upsolve AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Upsolve AI
provider_slug: upsolve-ai
slug: upsolve-ai-domain-security
source_filename: upsolve-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upsolve.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 04:35:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: upsolve.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upsolve-ai/security/upsolve-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Analytics
- Artificial Intelligence
- AI Agents
- Embedded Analytics
- Data
- MCP
---

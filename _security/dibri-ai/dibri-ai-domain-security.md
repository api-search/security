---
api_specs:
- filename: dibri-ai-openapi-generated.yml
  format: yaml
  label: Dibri API
  slug: dibri-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dibri-ai/openapi/_ae-authored/dibri-ai-openapi-generated.yml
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
  domain: dibri.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 21:46:07 2027 GMT
  host: dibri.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dibri Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dibri, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dibri
provider_slug: dibri-ai
slug: dibri-ai-domain-security
source_filename: dibri-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dibri.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:46:07 2027 GMT\n  hsts: null\ndomains:\n- domain: dibri.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dibri-ai/security/dibri-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- AI Agents
- Knowledge Base
- RAG
- Customer Service
- MCP
- REST API
---

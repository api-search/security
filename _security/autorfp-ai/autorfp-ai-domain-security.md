---
api_specs:
- filename: autorfp-ai-discovery-api-openapi.yml
  format: yaml
  label: AutoRFP.ai Discovery API
  slug: autorfp-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-discovery-api-openapi.yml
- filename: autorfp-ai-mcp-api-openapi.yml
  format: yaml
  label: AutoRFP.ai MCP API
  slug: autorfp-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autorfp.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Jun 24 03:10:51 2027 GMT
  host: autorfp.ai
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
name: AutoRFP.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoRFP.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AutoRFP.ai
provider_slug: autorfp-ai
slug: autorfp-ai-domain-security
source_filename: autorfp-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autorfp.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 03:10:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: autorfp.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autorfp-ai/security/autorfp-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- RFP
- Automation
- Software-as-a-Service
- Fintech
---

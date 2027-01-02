---
api_specs:
- filename: otobiz-ai-openapi-generated.yml
  format: yaml
  label: Otobiz API
  slug: otobiz-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/otobiz-ai/openapi/_ae-authored/otobiz-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:support@otobiz.ai"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: otobiz.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jun 19 15:45:07 2027 GMT
  host: otobiz.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 15:45:07 2027 GMT
  host: api.otobiz.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 15:45:07 2027 GMT
  host: mcp.otobiz.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Otobiz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Otobiz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Otobiz
provider_slug: otobiz-ai
slug: otobiz-ai-domain-security
source_filename: otobiz-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: otobiz.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 15:45:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.otobiz.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 15:45:07 2027 GMT\n  hsts: null\n- host: mcp.otobiz.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 15:45:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: otobiz.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:support@otobiz.ai\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/otobiz-ai/security/otobiz-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Social Media Automation
- Unified Inbox
- Creator Tools
- Business Messaging
- AI Agents
- Scheduler
- MCP
- Instagram
- Automation
- Webhook
---

---
api_specs:
- filename: Public-APIs
  format: yaml
  label: Kore.ai AI for Service Platform APIs
  slug: koreai-ai-for-service-platform-apis
  spec_type: Postman
  url: https://github.com/Koredotcom/Public-APIs
- filename: koreai-chat-api-openapi.yml
  format: yaml
  label: Kore.ai Chat API
  slug: koreai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koreai/openapi/koreai-chat-api-openapi.yml
- filename: koreai-conversation-api-openapi.yml
  format: yaml
  label: Kore.ai Conversation API
  slug: koreai-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koreai/openapi/koreai-conversation-api-openapi.yml
- filename: koreai-workflows-api-openapi.yml
  format: yaml
  label: Kore.ai Workflows API
  slug: koreai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koreai/openapi/koreai-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kore.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: www.kore.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: docs.kore.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: platform.kore.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kore.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kore.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kore.ai
provider_slug: koreai
slug: koreai-domain-security
source_filename: koreai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kore.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\n- host: docs.kore.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: platform.kore.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kore.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/koreai/security/koreai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Agents
- Agent Platform
- Contact Center
- Customer Experience
- Employee Experience
- Voice
- Automation
- MCP
- Enterprise Software
---

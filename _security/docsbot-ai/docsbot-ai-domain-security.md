---
api_specs:
- filename: docsbot-ai-docsbot-chat-api-api-openapi.yml
  format: yaml
  label: docsbot-ai DocsBot Chat API
  slug: docsbot-ai-docsbot-chat-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsbot-ai/openapi/docsbot-ai-docsbot-chat-api-api-openapi.yml
- filename: docsbot-ai-libraries-api-openapi.yml
  format: yaml
  label: docsbot-ai Libraries API
  slug: docsbot-ai-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsbot-ai/openapi/docsbot-ai-libraries-api-openapi.yml
- filename: docsbot-ai-teams-api-openapi.yml
  format: yaml
  label: docsbot-ai Teams API
  slug: docsbot-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsbot-ai/openapi/docsbot-ai-teams-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: docsbot.ai
    published: true
  dnssec: true
  dnssec_validated: false
  domain: docsbot.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 25 06:00:18 2027 GMT
  host: docsbot.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 10:43:06 2027 GMT
  host: api.docsbot.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: docsbot-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for docsbot-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: docsbot-ai
provider_slug: docsbot-ai
slug: docsbot-ai-domain-security
source_filename: docsbot-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docsbot.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:00:18 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.docsbot.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:43:06 2027 GMT\n  hsts: null\ndomains:\n- domain: docsbot.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: docsbot.ai\n      alpn:\n      - h2\n \
  \   agents: []\n"
source_yaml_url: https://artifacts.apis.io/docsbot-ai/security/docsbot-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Chatbots
- Automation
- Customer Service
---

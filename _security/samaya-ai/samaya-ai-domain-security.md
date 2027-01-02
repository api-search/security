---
api_specs:
- filename: samaya-ai-organizations-api-openapi.yml
  format: yaml
  label: Samaya AI Organizations API
  slug: samaya-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samaya-ai/openapi/samaya-ai-organizations-api-openapi.yml
- filename: samaya-ai-teams-api-openapi.yml
  format: yaml
  label: Samaya AI Teams API
  slug: samaya-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samaya-ai/openapi/samaya-ai-teams-api-openapi.yml
- filename: samaya-ai-users-api-openapi.yml
  format: yaml
  label: Samaya AI Users API
  slug: samaya-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samaya-ai/openapi/samaya-ai-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@samaya.ai"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: samaya.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  7 21:50:51 2027 GMT
  host: samaya.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 21:50:51 2027 GMT
  host: mcp.samaya.ai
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
- cert_expires: Mar  7 21:50:51 2027 GMT
  host: app.samaya.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Samaya AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Samaya AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Samaya AI
provider_slug: samaya-ai
slug: samaya-ai-domain-security
source_filename: samaya-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: samaya.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:50:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.samaya.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:50:51 2027 GMT\n  hsts: null\n- host: app.samaya.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:50:51 2027 GMT\n  hsts: false\ndomains:\n- domain: samaya.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@samaya.ai\"\
  \n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/samaya-ai/security/samaya-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Financial Services
- Investment Research
- AI Agents
- MCP
- Agent-Native
- Capital Markets
- Enterprise Search
- Retrieval
- GraphQL
---

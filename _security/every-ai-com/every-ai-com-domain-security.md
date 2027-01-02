---
api_specs:
- filename: every-ai-com-agent-api-openapi.yml
  format: yaml
  label: EveryAI Agent API
  slug: every-ai-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-agent-api-openapi.yml
- filename: every-ai-com-compare-api-openapi.yml
  format: yaml
  label: EveryAI Compare API
  slug: every-ai-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-compare-api-openapi.yml
- filename: every-ai-com-price-api-openapi.yml
  format: yaml
  label: EveryAI Price API
  slug: every-ai-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-price-api-openapi.yml
- filename: every-ai-com-recommend-api-openapi.yml
  format: yaml
  label: EveryAI Recommend API
  slug: every-ai-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-recommend-api-openapi.yml
- filename: every-ai-com-tools-api-openapi.yml
  format: yaml
  label: EveryAI Tools API
  slug: every-ai-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: every-ai.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
hosts:
- cert_expires: Mar  7 12:15:59 2027 GMT
  host: every-ai.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EveryAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EveryAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EveryAI
provider_slug: every-ai-com
slug: every-ai-com-domain-security
source_filename: every-ai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: every-ai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:15:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: every-ai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/every-ai-com/security/every-ai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Tools
- Directory
- Recommendations
- Agent-Native
- MCP
- A2A
- Agent Skills
- Search
- Company
---

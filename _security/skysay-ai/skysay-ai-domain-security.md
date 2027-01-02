---
api_specs:
- filename: skysay-ai-account-api-openapi.yml
  format: yaml
  label: Skysay Account API
  slug: skysay-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-account-api-openapi.yml
- filename: skysay-ai-agents-api-openapi.yml
  format: yaml
  label: Skysay Agents API
  slug: skysay-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-agents-api-openapi.yml
- filename: skysay-ai-billing-api-openapi.yml
  format: yaml
  label: Skysay Billing API
  slug: skysay-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-billing-api-openapi.yml
- filename: skysay-ai-calls-api-openapi.yml
  format: yaml
  label: Skysay Calls API
  slug: skysay-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-calls-api-openapi.yml
- filename: skysay-ai-campaigns-api-openapi.yml
  format: yaml
  label: Skysay Campaigns API
  slug: skysay-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-campaigns-api-openapi.yml
- filename: skysay-ai-integrations-api-openapi.yml
  format: yaml
  label: Skysay Integrations API
  slug: skysay-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-integrations-api-openapi.yml
- filename: skysay-ai-knowledge-api-openapi.yml
  format: yaml
  label: Skysay Knowledge API
  slug: skysay-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-knowledge-api-openapi.yml
- filename: skysay-ai-mcp-api-openapi.yml
  format: yaml
  label: Skysay MCP API
  slug: skysay-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-mcp-api-openapi.yml
- filename: skysay-ai-messages-api-openapi.yml
  format: yaml
  label: Skysay Messages API
  slug: skysay-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-messages-api-openapi.yml
- filename: skysay-ai-numbers-api-openapi.yml
  format: yaml
  label: Skysay Numbers API
  slug: skysay-ai-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-numbers-api-openapi.yml
- filename: skysay-ai-self-hosting-api-openapi.yml
  format: yaml
  label: Skysay Self Hosting API
  slug: skysay-ai-self-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-self-hosting-api-openapi.yml
- filename: skysay-ai-text-to-speech-api-openapi.yml
  format: yaml
  label: Skysay Text to speech API
  slug: skysay-ai-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-text-to-speech-api-openapi.yml
- filename: skysay-ai-verification-api-openapi.yml
  format: yaml
  label: Skysay Verification API
  slug: skysay-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skysay-ai/openapi/skysay-ai-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skysay.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 21:22:54 2027 GMT
  host: skysay.ai
  hsts: false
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
- cert_expires: Feb 10 14:02:25 2027 GMT
  host: api.skysay.ai
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Skysay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skysay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Skysay
provider_slug: skysay-ai
slug: skysay-ai-domain-security
source_filename: skysay-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skysay.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:22:54 2027 GMT\n  hsts: false\n- host: api.skysay.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:02:25 2027 GMT\n  hsts: false\ndomains:\n- domain: skysay.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skysay-ai/security/skysay-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Telephony
- Artificial Intelligence
- Voice
- Software-as-a-Service
- Communications
---

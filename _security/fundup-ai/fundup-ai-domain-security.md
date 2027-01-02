---
api_specs:
- filename: fundup-ai-account-api-openapi.yml
  format: yaml
  label: Fundup AI Account API
  slug: fundup-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-account-api-openapi.yml
- filename: fundup-ai-companies-api-openapi.yml
  format: yaml
  label: Fundup AI Companies API
  slug: fundup-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-companies-api-openapi.yml
- filename: fundup-ai-legacy-api-openapi.yml
  format: yaml
  label: Fundup AI Legacy API
  slug: fundup-ai-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-legacy-api-openapi.yml
- filename: fundup-ai-signals-api-openapi.yml
  format: yaml
  label: Fundup AI Signals API
  slug: fundup-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-signals-api-openapi.yml
- filename: fundup-ai-webhooks-api-openapi.yml
  format: yaml
  label: Fundup AI Webhooks API
  slug: fundup-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fundup.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 22:43:59 2027 GMT
  host: fundup.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fundup AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fundup AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fundup AI
provider_slug: fundup-ai
slug: fundup-ai-domain-security
source_filename: fundup-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fundup.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:43:59 2027 GMT\n  hsts: false\ndomains:\n- domain: fundup.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fundup-ai/security/fundup-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Funding Data
- Sales Intelligence
- Lead Generation
- B2B Data
- MCP
- Webhook
- Startups
---

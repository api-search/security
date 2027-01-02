---
api_specs:
- filename: aivikings-ai-prices-api-openapi.yml
  format: yaml
  label: AiVikings.ai Prices API
  slug: aivikings-ai-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivikings-ai/openapi/aivikings-ai-prices-api-openapi.yml
- filename: aivikings-ai-pricing-api-openapi.yml
  format: yaml
  label: AiVikings.ai Pricing API
  slug: aivikings-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivikings-ai/openapi/aivikings-ai-pricing-api-openapi.yml
- filename: aivikings-ai-quote-api-openapi.yml
  format: yaml
  label: AiVikings.ai Quote API
  slug: aivikings-ai-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivikings-ai/openapi/aivikings-ai-quote-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: aivikings.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: aivikings.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 14:25:05 2027 GMT
  host: aivikings.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  2 17:30:50 2027 GMT
  host: api.aivikings.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AiVikings.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AiVikings.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AiVikings.ai
provider_slug: aivikings-ai
slug: aivikings-ai-domain-security
source_filename: aivikings-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aivikings.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:25:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aivikings.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:30:50 2027 GMT\n  hsts: null\ndomains:\n- domain: aivikings.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: aivikings.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/aivikings-ai/security/aivikings-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Domain Registrar
- MCP
- REST API
- DNS
- Automation
---

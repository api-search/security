---
api_specs:
- filename: embercopilot-ai-eligibility-api-openapi.yml
  format: yaml
  label: Ember Eligibility API
  slug: eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-eligibility-api-openapi.yml
- filename: embercopilot-ai-charge-capture-api-openapi.yml
  format: yaml
  label: Ember AI Charge Capture API
  slug: embercopilot-ai-charge-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-charge-capture-api-openapi.yml
- filename: embercopilot-ai-coding-audit-api-openapi.yml
  format: yaml
  label: Ember AI Coding Audit API
  slug: embercopilot-ai-coding-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-coding-audit-api-openapi.yml
- filename: embercopilot-ai-e-m-coding-api-openapi.yml
  format: yaml
  label: Ember AI E/M Coding API
  slug: embercopilot-ai-e-m-coding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-e-m-coding-api-openapi.yml
- filename: embercopilot-ai-edi-api-openapi.yml
  format: yaml
  label: Ember AI Edi API
  slug: embercopilot-ai-edi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-edi-api-openapi.yml
- filename: embercopilot-ai-medicare-discovery-api-openapi.yml
  format: yaml
  label: Ember AI Medicare Discovery API
  slug: embercopilot-ai-medicare-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-medicare-discovery-api-openapi.yml
- filename: embercopilot-ai-payers-api-openapi.yml
  format: yaml
  label: Ember AI Payers API
  slug: embercopilot-ai-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-payers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: embercopilot.ai
  spf: true
hosts:
- cert_expires: Feb 10 05:04:17 2027 GMT
  host: www.embercopilot.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ember AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ember AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ember AI
provider_slug: embercopilot-ai
slug: embercopilot-ai-domain-security
source_filename: embercopilot-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.embercopilot.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:04:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: embercopilot.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/embercopilot-ai/security/embercopilot-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Medical Coding
- Artificial Intelligence
- Insurance Eligibility
- EDI
- Prior Authorization
---

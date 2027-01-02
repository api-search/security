---
api_specs:
- filename: tadeus-api-attempts-api-openapi.yml
  format: yaml
  label: Tadeus API Attempts API
  slug: tadeus-api-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-attempts-api-openapi.yml
- filename: tadeus-api-billing-api-openapi.yml
  format: yaml
  label: Tadeus API Billing API
  slug: tadeus-api-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-billing-api-openapi.yml
- filename: tadeus-api-campaigns-api-openapi.yml
  format: yaml
  label: Tadeus API Campaigns API
  slug: tadeus-api-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-campaigns-api-openapi.yml
- filename: tadeus-api-insights-api-openapi.yml
  format: yaml
  label: Tadeus API Insights API
  slug: tadeus-api-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-insights-api-openapi.yml
- filename: tadeus-api-organisation-api-openapi.yml
  format: yaml
  label: Tadeus API Organisation API
  slug: tadeus-api-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-organisation-api-openapi.yml
- filename: tadeus-api-results-api-openapi.yml
  format: yaml
  label: Tadeus API Results API
  slug: tadeus-api-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-results-api-openapi.yml
- filename: tadeus-api-sessions-api-openapi.yml
  format: yaml
  label: Tadeus API Sessions API
  slug: tadeus-api-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-sessions-api-openapi.yml
- filename: tadeus-api-templates-api-openapi.yml
  format: yaml
  label: Tadeus API Templates API
  slug: tadeus-api-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-templates-api-openapi.yml
- filename: tadeus-api-transcripts-api-openapi.yml
  format: yaml
  label: Tadeus API Transcripts API
  slug: tadeus-api-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tadeus-api/openapi/tadeus-api-transcripts-api-openapi.yml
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
  domain: tadeus.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 12:12:28 2027 GMT
  host: tadeus.net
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
- cert_expires: Feb  4 12:12:28 2027 GMT
  host: app.tadeus.net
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
name: Tadeus API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tadeus API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tadeus API
provider_slug: tadeus-api
slug: tadeus-api-domain-security
source_filename: tadeus-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tadeus.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:12:28 2027 GMT\n  hsts: false\n- host: app.tadeus.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:12:28 2027 GMT\n  hsts: false\ndomains:\n- domain: tadeus.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tadeus-api/security/tadeus-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Voice AI
- Research
- Interviews
- Workforce
- Human Resources
- Conversational AI
- Employee Experience
- AI Agents
- MCP
- EU AI Act
- Compliance
- Employee Engagement
---

---
api_specs:
- filename: corridor-dashboard-api-openapi.yml
  format: yaml
  label: Corridor Dashboard API
  slug: corridor-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-dashboard-api-openapi.yml
- filename: corridor-findings-api-openapi.yml
  format: yaml
  label: Corridor Findings API
  slug: corridor-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-findings-api-openapi.yml
- filename: corridor-guardrails-api-openapi.yml
  format: yaml
  label: Corridor Guardrails API
  slug: corridor-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-guardrails-api-openapi.yml
- filename: corridor-pr-reviews-api-openapi.yml
  format: yaml
  label: Corridor PR Reviews API
  slug: corridor-pr-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-pr-reviews-api-openapi.yml
- filename: corridor-projects-api-openapi.yml
  format: yaml
  label: Corridor Projects API
  slug: corridor-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-projects-api-openapi.yml
- filename: corridor-teams-api-openapi.yml
  format: yaml
  label: Corridor Teams API
  slug: corridor-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corridor.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb 17 13:58:31 2027 GMT
  host: corridor.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 18:47:38 2027 GMT
  host: docs.corridor.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: app.corridor.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Corridor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corridor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Corridor
provider_slug: corridor
slug: corridor-domain-security
source_filename: corridor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corridor.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:58:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.corridor.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:47:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.corridor.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: corridor.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  mx: 1\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corridor/security/corridor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Application Security
- AI Coding
- Code Security
- Developer Tools
- Guardrails
- MCP
- Static Analysis
- DevSecOps
---

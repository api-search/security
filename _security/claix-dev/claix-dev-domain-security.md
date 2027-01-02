---
api_specs:
- filename: claix-dev-agents-api-openapi.yml
  format: yaml
  label: Claix Agents API
  slug: claix-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-agents-api-openapi.yml
- filename: claix-dev-guards-api-openapi.yml
  format: yaml
  label: Claix Guards API
  slug: claix-dev-guards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-guards-api-openapi.yml
- filename: claix-dev-retrieve-api-openapi.yml
  format: yaml
  label: Claix Retrieve API
  slug: claix-dev-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-retrieve-api-openapi.yml
- filename: claix-dev-routes-api-openapi.yml
  format: yaml
  label: Claix Routes API
  slug: claix-dev-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-routes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: claix.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 21:59:37 2027 GMT
  host: www.claix.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 20:32:48 2027 GMT
  host: claix.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Claix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Claix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Claix
provider_slug: claix-dev
slug: claix-dev-domain-security
source_filename: claix-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.claix.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 21:59:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: claix.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:32:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: claix.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/claix-dev/security/claix-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SQL
- Database Security
- AI Agents
- Guardrails
- Rollback
- Data Retrieval
- MCP
- A2A
- Open Source
- Spain
- Company
---

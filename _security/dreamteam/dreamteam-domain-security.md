---
api_specs:
- filename: dreamteam-find-records-api-openapi.yml
  format: yaml
  label: Dreamteam Find Records API
  slug: dreamteam-find-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-find-records-api-openapi.yml
- filename: dreamteam-pipelines-api-openapi.yml
  format: yaml
  label: Dreamteam Pipelines API
  slug: dreamteam-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-pipelines-api-openapi.yml
- filename: dreamteam-records-api-openapi.yml
  format: yaml
  label: Dreamteam Records API
  slug: dreamteam-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-records-api-openapi.yml
- filename: dreamteam-schema-api-openapi.yml
  format: yaml
  label: Dreamteam Schema API
  slug: dreamteam-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-schema-api-openapi.yml
- filename: dreamteam-tasks-api-openapi.yml
  format: yaml
  label: Dreamteam Tasks API
  slug: dreamteam-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-tasks-api-openapi.yml
- filename: dreamteam-users-api-openapi.yml
  format: yaml
  label: Dreamteam Users API
  slug: dreamteam-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: dreamteam.ai
  spf: true
hosts:
- cert_expires: Jan 22 18:23:32 2027 GMT
  host: www.dreamteam.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dreamteam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dreamteam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dreamteam
provider_slug: dreamteam
slug: dreamteam-domain-security
source_filename: dreamteam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dreamteam.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:23:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dreamteam.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dreamteam/security/dreamteam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- AI Agents
- B2B
- MCP
---

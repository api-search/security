---
api_specs:
- filename: parley-accounts-api-openapi.yml
  format: yaml
  label: Parley Accounts API
  slug: parley-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-accounts-api-openapi.yml
- filename: parley-activity-api-openapi.yml
  format: yaml
  label: Parley Activity API
  slug: parley-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-activity-api-openapi.yml
- filename: parley-automations-api-openapi.yml
  format: yaml
  label: Parley Automations API
  slug: parley-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-automations-api-openapi.yml
- filename: parley-contacts-api-openapi.yml
  format: yaml
  label: Parley Contacts API
  slug: parley-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-contacts-api-openapi.yml
- filename: parley-fields-api-openapi.yml
  format: yaml
  label: Parley Fields API
  slug: parley-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-fields-api-openapi.yml
- filename: parley-files-api-openapi.yml
  format: yaml
  label: Parley Files API
  slug: parley-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-files-api-openapi.yml
- filename: parley-notes-api-openapi.yml
  format: yaml
  label: Parley Notes API
  slug: parley-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-notes-api-openapi.yml
- filename: parley-projects-api-openapi.yml
  format: yaml
  label: Parley Projects API
  slug: parley-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-projects-api-openapi.yml
- filename: parley-relationships-api-openapi.yml
  format: yaml
  label: Parley Relationships API
  slug: parley-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-relationships-api-openapi.yml
- filename: parley-sessions-api-openapi.yml
  format: yaml
  label: Parley Sessions API
  slug: parley-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-sessions-api-openapi.yml
- filename: parley-shared-spaces-api-openapi.yml
  format: yaml
  label: Parley Shared spaces API
  slug: parley-shared-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-shared-spaces-api-openapi.yml
- filename: parley-skills-api-openapi.yml
  format: yaml
  label: Parley Skills API
  slug: parley-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-skills-api-openapi.yml
- filename: parley-syncs-api-openapi.yml
  format: yaml
  label: Parley Syncs API
  slug: parley-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-syncs-api-openapi.yml
- filename: parley-tasks-api-openapi.yml
  format: yaml
  label: Parley Tasks API
  slug: parley-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-tasks-api-openapi.yml
- filename: parley-templates-api-openapi.yml
  format: yaml
  label: Parley Templates API
  slug: parley-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-templates-api-openapi.yml
- filename: parley-users-api-openapi.yml
  format: yaml
  label: Parley Users API
  slug: parley-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: parley.so
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Jan 31 06:44:26 2027 GMT
  host: parley.so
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Parley Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parley, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Parley
provider_slug: parley
slug: parley-domain-security
source_filename: parley-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parley.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 06:44:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: parley.so\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parley/security/parley-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Legal
- Legal Tech
- Artificial Intelligence
- Case Management
- Law Firms
- AI Agents
- MCP
---

---
api_specs:
- filename: giljo-ai-account-deletion-api-openapi.yml
  format: yaml
  label: giljo-ai Account Deletion API
  slug: giljo-ai-account-deletion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-account-deletion-api-openapi.yml
- filename: giljo-ai-account-lifecycle-api-openapi.yml
  format: yaml
  label: giljo-ai Account Lifecycle API
  slug: giljo-ai-account-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-account-lifecycle-api-openapi.yml
- filename: giljo-ai-auth-api-openapi.yml
  format: yaml
  label: giljo-ai Auth API
  slug: giljo-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-auth-api-openapi.yml
- filename: giljo-ai-comm-threads-api-openapi.yml
  format: yaml
  label: giljo-ai Comm Threads API
  slug: giljo-ai-comm-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-comm-threads-api-openapi.yml
- filename: giljo-ai-connected-accounts-api-openapi.yml
  format: yaml
  label: giljo-ai Connected Accounts API
  slug: giljo-ai-connected-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-connected-accounts-api-openapi.yml
- filename: giljo-ai-health-api-openapi.yml
  format: yaml
  label: giljo-ai Health API
  slug: giljo-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-health-api-openapi.yml
- filename: giljo-ai-legal-api-openapi.yml
  format: yaml
  label: giljo-ai Legal API
  slug: giljo-ai-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-legal-api-openapi.yml
- filename: giljo-ai-oauth-api-openapi.yml
  format: yaml
  label: giljo-ai OAuth API
  slug: giljo-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-oauth-api-openapi.yml
- filename: giljo-ai-oauth-dcr-api-openapi.yml
  format: yaml
  label: giljo-ai OAUTH Dcr API
  slug: giljo-ai-oauth-dcr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-oauth-dcr-api-openapi.yml
- filename: giljo-ai-social-login-api-openapi.yml
  format: yaml
  label: giljo-ai Social Login API
  slug: giljo-ai-social-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-social-login-api-openapi.yml
- filename: giljo-ai-task-statuses-api-openapi.yml
  format: yaml
  label: giljo-ai Task Statuses API
  slug: giljo-ai-task-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-task-statuses-api-openapi.yml
- filename: giljo-ai-tasks-api-openapi.yml
  format: yaml
  label: giljo-ai Tasks API
  slug: giljo-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-tasks-api-openapi.yml
- filename: giljo-ai-users-api-openapi.yml
  format: yaml
  label: giljo-ai Users API
  slug: giljo-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giljo-ai/openapi/giljo-ai-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: giljo.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 17:49:44 2027 GMT
  host: giljo.ai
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
- cert_expires: Jan 20 02:49:17 2027 GMT
  host: amh.giljo.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: giljo-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for giljo-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: giljo-ai
provider_slug: giljo-ai
slug: giljo-ai-domain-security
source_filename: giljo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: giljo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:49:44 2027 GMT\n  hsts: false\n- host: amh.giljo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 02:49:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: giljo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/giljo-ai/security/giljo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- Collaboration
- Platform
---

---
api_specs:
- filename: superai-auth-api-openapi.yml
  format: yaml
  label: Super.ai Auth API
  slug: superai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-auth-api-openapi.yml
- filename: superai-files-api-openapi.yml
  format: yaml
  label: Super.ai Files API
  slug: superai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-files-api-openapi.yml
- filename: superai-flow-executions-api-openapi.yml
  format: yaml
  label: Super.ai Flow Executions API
  slug: superai-flow-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-flow-executions-api-openapi.yml
- filename: superai-flows-api-openapi.yml
  format: yaml
  label: Super.ai Flows API
  slug: superai-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-flows-api-openapi.yml
- filename: superai-human-review-tasks-api-openapi.yml
  format: yaml
  label: Super.ai Human Review Tasks API
  slug: superai-human-review-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-human-review-tasks-api-openapi.yml
- filename: superai-integrations-api-openapi.yml
  format: yaml
  label: Super.ai Integrations API
  slug: superai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-integrations-api-openapi.yml
- filename: superai-models-api-openapi.yml
  format: yaml
  label: Super.ai Models API
  slug: superai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-models-api-openapi.yml
- filename: superai-organizations-api-openapi.yml
  format: yaml
  label: Super.ai Organizations API
  slug: superai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-organizations-api-openapi.yml
- filename: superai-plugins-api-openapi.yml
  format: yaml
  label: Super.ai Plugins API
  slug: superai-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-plugins-api-openapi.yml
- filename: superai-profile-api-openapi.yml
  format: yaml
  label: Super.ai Profile API
  slug: superai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-profile-api-openapi.yml
- filename: superai-service-accounts-api-openapi.yml
  format: yaml
  label: Super.ai Service Accounts API
  slug: superai-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-service-accounts-api-openapi.yml
- filename: superai-sso-api-openapi.yml
  format: yaml
  label: Super.ai SSO API
  slug: superai-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-sso-api-openapi.yml
- filename: superai-task-data-api-openapi.yml
  format: yaml
  label: Super.ai Task Data API
  slug: superai-task-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-task-data-api-openapi.yml
- filename: superai-task-executions-api-openapi.yml
  format: yaml
  label: Super.ai Task Executions API
  slug: superai-task-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-task-executions-api-openapi.yml
- filename: superai-task-executors-api-openapi.yml
  format: yaml
  label: Super.ai Task Executors API
  slug: superai-task-executors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-task-executors-api-openapi.yml
- filename: superai-task-outputs-api-openapi.yml
  format: yaml
  label: Super.ai Task Outputs API
  slug: superai-task-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-task-outputs-api-openapi.yml
- filename: superai-task-tags-api-openapi.yml
  format: yaml
  label: Super.ai Task Tags API
  slug: superai-task-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-task-tags-api-openapi.yml
- filename: superai-webhook-data-api-openapi.yml
  format: yaml
  label: Super.ai Webhook Data API
  slug: superai-webhook-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-webhook-data-api-openapi.yml
- filename: superai-worker-groups-api-openapi.yml
  format: yaml
  label: Super.ai Worker Groups API
  slug: superai-worker-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superai/openapi/superai-worker-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:engineering@super.ai"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: super.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.super.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 09:41:00 2027 GMT
  host: docs.flows.super.ai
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
- cert_expires: Jan 23 15:17:15 2027 GMT
  host: flows.super.ai
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Super.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Super.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Super.ai
provider_slug: superai
slug: superai-domain-security
source_filename: superai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.super.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.flows.super.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 09:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: flows.super.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:17:15 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: super.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:engineering@super.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superai/security/superai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ai Enterprise Software
- Intelligent Document Processing
- Document Processing
- Workflow Orchestration
- Automation
- Human-in-the-loop
- Artificial Intelligence
- REST API
---

---
api_specs:
- filename: askui-access-tokens-api-openapi.yml
  format: yaml
  label: AskUI Access Tokens API
  slug: askui-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-access-tokens-api-openapi.yml
- filename: askui-agent-executions-api-openapi.yml
  format: yaml
  label: AskUI Agent Executions API
  slug: askui-agent-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-agent-executions-api-openapi.yml
- filename: askui-agents-api-openapi.yml
  format: yaml
  label: AskUI Agents API
  slug: askui-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-agents-api-openapi.yml
- filename: askui-analytics-api-openapi.yml
  format: yaml
  label: AskUI Analytics API
  slug: askui-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-analytics-api-openapi.yml
- filename: askui-auth-api-openapi.yml
  format: yaml
  label: AskUI Auth API
  slug: askui-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-auth-api-openapi.yml
- filename: askui-billing-api-openapi.yml
  format: yaml
  label: AskUI Billing API
  slug: askui-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-billing-api-openapi.yml
- filename: askui-dashboard-api-openapi.yml
  format: yaml
  label: AskUI Dashboard API
  slug: askui-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-dashboard-api-openapi.yml
- filename: askui-files-api-openapi.yml
  format: yaml
  label: AskUI Files API
  slug: askui-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-files-api-openapi.yml
- filename: askui-invites-api-openapi.yml
  format: yaml
  label: AskUI Invites API
  slug: askui-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-invites-api-openapi.yml
- filename: askui-runner-jobs-api-openapi.yml
  format: yaml
  label: AskUI Runner Jobs API
  slug: askui-runner-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-runner-jobs-api-openapi.yml
- filename: askui-runs-api-openapi.yml
  format: yaml
  label: AskUI Runs API
  slug: askui-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-runs-api-openapi.yml
- filename: askui-schedules-api-openapi.yml
  format: yaml
  label: AskUI Schedules API
  slug: askui-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-schedules-api-openapi.yml
- filename: askui-tools-api-openapi.yml
  format: yaml
  label: AskUI Tools API
  slug: askui-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-tools-api-openapi.yml
- filename: askui-workspace-memberships-api-openapi.yml
  format: yaml
  label: AskUI Workspace Memberships API
  slug: askui-workspace-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-workspace-memberships-api-openapi.yml
- filename: askui-workspaces-api-openapi.yml
  format: yaml
  label: AskUI Workspaces API
  slug: askui-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askui/openapi/askui-workspaces-api-openapi.yml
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
  domain: askui.com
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
  - stripe
hosts:
- cert_expires: Feb 21 11:53:07 2027 GMT
  host: www.askui.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 15:23:48 2027 GMT
  host: docs.askui.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 11:53:07 2027 GMT
  host: workspaces.askui.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AskUI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AskUI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AskUI
provider_slug: askui
slug: askui-domain-security
source_filename: askui-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.askui.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 11:53:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.askui.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:23:48 2027 GMT\n  hsts: false\n- host: workspaces.askui.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 11:53:07 2027 GMT\n  hsts: null\ndomains:\n- domain: askui.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askui/security/askui-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Test Automation
- UI Automation
- AI Agents
- Computer Use
- Vision Agent
- Quality Assurance
- Mobile Testing
- RPA
---

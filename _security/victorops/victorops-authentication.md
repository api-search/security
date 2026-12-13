---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: victorops-alert-rules-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Alert Rules API
  slug: victorops-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-alert-rules-api-openapi.yml
- filename: victorops-alerts-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Alerts API
  slug: victorops-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-alerts-api-openapi.yml
- filename: victorops-chat-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Chat API
  slug: victorops-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-chat-api-openapi.yml
- filename: victorops-escalation-policies-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Escalation Policies API
  slug: victorops-escalation-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-escalation-policies-api-openapi.yml
- filename: victorops-incidents-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Incidents API
  slug: victorops-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-incidents-api-openapi.yml
- filename: victorops-maintenance-mode-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Maintenance Mode API
  slug: victorops-maintenance-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-maintenance-mode-api-openapi.yml
- filename: victorops-notes-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Notes API
  slug: victorops-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-notes-api-openapi.yml
- filename: victorops-on-call-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) On Call API
  slug: victorops-on-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-on-call-api-openapi.yml
- filename: victorops-personal-paging-policies-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Personal Paging Policies API
  slug: victorops-personal-paging-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-personal-paging-policies-api-openapi.yml
- filename: victorops-personal-paging-policy-values-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Personal Paging Policy Values API
  slug: victorops-personal-paging-policy-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-personal-paging-policy-values-api-openapi.yml
- filename: victorops-reporting-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Reporting API
  slug: victorops-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-reporting-api-openapi.yml
- filename: victorops-rotations-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Rotations API
  slug: victorops-rotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-rotations-api-openapi.yml
- filename: victorops-routing-keys-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Routing Keys API
  slug: victorops-routing-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-routing-keys-api-openapi.yml
- filename: victorops-scheduled-overrides-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Scheduled Overrides API
  slug: victorops-scheduled-overrides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-scheduled-overrides-api-openapi.yml
- filename: victorops-stakeholders-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Stakeholders API
  slug: victorops-stakeholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-stakeholders-api-openapi.yml
- filename: victorops-teams-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Teams API
  slug: victorops-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-teams-api-openapi.yml
- filename: victorops-user-contact-methods-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) User Contact Methods API
  slug: victorops-user-contact-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-user-contact-methods-api-openapi.yml
- filename: victorops-user-paging-policies-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) User Paging Policies API
  slug: victorops-user-paging-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-user-paging-policies-api-openapi.yml
- filename: victorops-users-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Users API
  slug: victorops-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-users-api-openapi.yml
- filename: victorops-webhooks-api-openapi.yml
  format: yaml
  label: Splunk On-Call (VictorOps) Webhooks API
  slug: victorops-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victorops/openapi/victorops-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Splunk On-Call (VictorOps) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Splunk On-Call (VictorOps) secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Splunk On-Call (VictorOps)
provider_slug: victorops
scheme_count: 2
schemes:
- in: header
  name: apiId
  parameter: X-VO-Api-Id
  sources:
  - openapi/victorops-openapi.yml
  type: apiKey
- in: header
  name: apiKey
  parameter: X-VO-Api-Key
  sources:
  - openapi/victorops-openapi.yml
  type: apiKey
slug: victorops-authentication
source_filename: victorops-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/victorops-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiId\n  type: apiKey\n  in: header\n  parameter: X-VO-Api-Id\n  sources:\n  - openapi/victorops-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-VO-Api-Key\n  sources:\n  - openapi/victorops-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/victorops/authentication/victorops-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Incident Management
- On-Call
- Alerting
- DevOps
- SRE
- Incident Response
- Observability
---

---
api_specs:
- filename: height-activities-api-openapi.yml
  format: yaml
  label: Height Activities API
  slug: height-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-activities-api-openapi.yml
- filename: height-field-templates-api-openapi.yml
  format: yaml
  label: Height Field Templates API
  slug: height-field-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-field-templates-api-openapi.yml
- filename: height-groups-api-openapi.yml
  format: yaml
  label: Height Groups API
  slug: height-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-groups-api-openapi.yml
- filename: height-lists-api-openapi.yml
  format: yaml
  label: Height Lists API
  slug: height-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-lists-api-openapi.yml
- filename: height-security-log-events-api-openapi.yml
  format: yaml
  label: Height Security Log Events API
  slug: height-security-log-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-security-log-events-api-openapi.yml
- filename: height-task-forms-api-openapi.yml
  format: yaml
  label: Height Task Forms API
  slug: height-task-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-task-forms-api-openapi.yml
- filename: height-tasks-api-openapi.yml
  format: yaml
  label: Height Tasks API
  slug: height-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-tasks-api-openapi.yml
- filename: height-users-api-openapi.yml
  format: yaml
  label: Height Users API
  slug: height-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-users-api-openapi.yml
- filename: height-workspace-api-openapi.yml
  format: yaml
  label: Height Workspace API
  slug: height-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/height/openapi/height-workspace-api-openapi.yml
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
  domain: height.app
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: height.app
  https: false
  https_record:
    present: false
- host: api.height.app
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Height Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Height, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Height
provider_slug: height
slug: height-domain-security
source_filename: height-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: height.app\n  https_record:\n    present: false\n  https: false\n- host: api.height.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: height.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/height/security/height-domain-security.yml
summary_line: DMARC
tags:
- Project Management
- Task Management
- Collaboration
- Productivity
- Workflow Automation
- Artificial Intelligence
- Defunct
---

---
api_specs:
- filename: kanban-attachments-api-openapi.yml
  format: yaml
  label: Kanban Tool Attachments API
  slug: kanban-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-attachments-api-openapi.yml
- filename: kanban-attachments-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Attachments.json API
  slug: kanban-attachments-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-attachments-json-api-openapi.yml
- filename: kanban-boards-api-openapi.yml
  format: yaml
  label: Kanban Tool Boards API
  slug: kanban-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-boards-api-openapi.yml
- filename: kanban-subtasks-api-openapi.yml
  format: yaml
  label: Kanban Tool Subtasks API
  slug: kanban-subtasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-subtasks-api-openapi.yml
- filename: kanban-subtasks-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Subtasks.json API
  slug: kanban-subtasks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-subtasks-json-api-openapi.yml
- filename: kanban-tasks-api-openapi.yml
  format: yaml
  label: Kanban Tool Tasks API
  slug: kanban-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-tasks-api-openapi.yml
- filename: kanban-tasks-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Tasks.json API
  slug: kanban-tasks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-tasks-json-api-openapi.yml
- filename: kanban-time-trackers-api-openapi.yml
  format: yaml
  label: Kanban Tool Time Trackers API
  slug: kanban-time-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-time-trackers-api-openapi.yml
- filename: kanban-time-trackers-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Time Trackers.json API
  slug: kanban-time-trackers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-time-trackers-json-api-openapi.yml
- filename: kanban-users-api-openapi.yml
  format: yaml
  label: Kanban Tool Users API
  slug: kanban-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-users-api-openapi.yml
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
  domain: kanbantool.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 09:19:38 2027 GMT
  host: kanbantool.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your_domain.kanbantool.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''your_domain'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kanban Tool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kanban Tool, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kanban Tool
provider_slug: kanban
slug: kanban-domain-security
source_filename: kanban-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kanbantool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 09:19:38 2027 GMT\n  hsts: null\n- host: your_domain.kanbantool.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''your_domain'\n  hsts: null\ndomains:\n- domain: kanbantool.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kanban/security/kanban-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agile
- Boards
- Kanban
- Project Management
- Task Management
- Time Tracking
- Workflows
---

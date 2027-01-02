---
api_specs:
- filename: microsoft-project-assignments-api-openapi.yml
  format: yaml
  label: Microsoft Project Assignments API
  slug: microsoft-project-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-assignments-api-openapi.yml
- filename: microsoft-project-calendars-api-openapi.yml
  format: yaml
  label: Microsoft Project Calendars API
  slug: microsoft-project-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-calendars-api-openapi.yml
- filename: microsoft-project-custom-fields-api-openapi.yml
  format: yaml
  label: Microsoft Project Custom Fields API
  slug: microsoft-project-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-custom-fields-api-openapi.yml
- filename: microsoft-project-enterprise-project-types-api-openapi.yml
  format: yaml
  label: Microsoft Project Enterprise Project Types API
  slug: microsoft-project-enterprise-project-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-enterprise-project-types-api-openapi.yml
- filename: microsoft-project-event-handlers-api-openapi.yml
  format: yaml
  label: Microsoft Project Event Handlers API
  slug: microsoft-project-event-handlers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-event-handlers-api-openapi.yml
- filename: microsoft-project-lookup-tables-api-openapi.yml
  format: yaml
  label: Microsoft Project Lookup Tables API
  slug: microsoft-project-lookup-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-lookup-tables-api-openapi.yml
- filename: microsoft-project-phases-api-openapi.yml
  format: yaml
  label: Microsoft Project Phases API
  slug: microsoft-project-phases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-phases-api-openapi.yml
- filename: microsoft-project-projects-api-openapi.yml
  format: yaml
  label: Microsoft Project Projects API
  slug: microsoft-project-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-projects-api-openapi.yml
- filename: microsoft-project-resources-api-openapi.yml
  format: yaml
  label: Microsoft Project Resources API
  slug: microsoft-project-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-resources-api-openapi.yml
- filename: microsoft-project-stages-api-openapi.yml
  format: yaml
  label: Microsoft Project Stages API
  slug: microsoft-project-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-stages-api-openapi.yml
- filename: microsoft-project-tasks-api-openapi.yml
  format: yaml
  label: Microsoft Project Tasks API
  slug: microsoft-project-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-tasks-api-openapi.yml
- filename: microsoft-project-timesheets-api-openapi.yml
  format: yaml
  label: Microsoft Project Timesheets API
  slug: microsoft-project-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-timesheets-api-openapi.yml
- filename: microsoft-project-workflow-activities-api-openapi.yml
  format: yaml
  label: Microsoft Project Workflow Activities API
  slug: microsoft-project-workflow-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-project/openapi/microsoft-project-workflow-activities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 19:07:52 2027 GMT
  host: developer.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Project Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Project, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Project
provider_slug: microsoft-project
slug: microsoft-project-domain-security
source_filename: microsoft-project-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: developer.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 19:07:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-project/security/microsoft-project-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Budgeting
- Gantt Charts
- Microsoft
- Project Management
- Resource Management
- Scheduling
- Task Management
- Project Portfolio Management
---

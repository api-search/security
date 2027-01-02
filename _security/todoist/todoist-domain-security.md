---
api_specs:
- filename: todoist-comments-api-openapi.yml
  format: yaml
  label: Todoist Comments API
  slug: todoist-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-comments-api-openapi.yml
- filename: todoist-labels-api-openapi.yml
  format: yaml
  label: Todoist Labels API
  slug: todoist-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-labels-api-openapi.yml
- filename: todoist-projects-api-openapi.yml
  format: yaml
  label: Todoist Projects API
  slug: todoist-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-projects-api-openapi.yml
- filename: todoist-reminders-api-openapi.yml
  format: yaml
  label: Todoist Reminders API
  slug: todoist-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-reminders-api-openapi.yml
- filename: todoist-sections-api-openapi.yml
  format: yaml
  label: Todoist Sections API
  slug: todoist-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-sections-api-openapi.yml
- filename: todoist-sync-api-openapi.yml
  format: yaml
  label: Todoist Sync API
  slug: todoist-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-sync-api-openapi.yml
- filename: todoist-tasks-api-openapi.yml
  format: yaml
  label: Todoist Tasks API
  slug: todoist-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-tasks-api-openapi.yml
- filename: todoist-user-api-openapi.yml
  format: yaml
  label: Todoist User API
  slug: todoist-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-user-api-openapi.yml
- filename: todoist-workspaces-api-openapi.yml
  format: yaml
  label: Todoist Workspaces API
  slug: todoist-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-workspaces-api-openapi.yml
- filename: todoist-activity-api-openapi.yml
  format: yaml
  label: Todoist Activity API
  slug: todoist-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-activity-api-openapi.yml
- filename: todoist-authorization-api-openapi.yml
  format: yaml
  label: Todoist Authorization API
  slug: todoist-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-authorization-api-openapi.yml
- filename: todoist-backups-api-openapi.yml
  format: yaml
  label: Todoist Backups API
  slug: todoist-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-backups-api-openapi.yml
- filename: todoist-billing-api-openapi.yml
  format: yaml
  label: Todoist Billing API
  slug: todoist-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-billing-api-openapi.yml
- filename: todoist-emails-api-openapi.yml
  format: yaml
  label: Todoist Emails API
  slug: todoist-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-emails-api-openapi.yml
- filename: todoist-filters-api-openapi.yml
  format: yaml
  label: Todoist Filters API
  slug: todoist-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-filters-api-openapi.yml
- filename: todoist-folders-api-openapi.yml
  format: yaml
  label: Todoist Folders API
  slug: todoist-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-folders-api-openapi.yml
- filename: todoist-ids-api-openapi.yml
  format: yaml
  label: Todoist IDs API
  slug: todoist-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-ids-api-openapi.yml
- filename: todoist-location-reminders-api-openapi.yml
  format: yaml
  label: Todoist Location reminders API
  slug: todoist-location-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-location-reminders-api-openapi.yml
- filename: todoist-templates-api-openapi.yml
  format: yaml
  label: Todoist Templates API
  slug: todoist-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-templates-api-openapi.yml
- filename: todoist-uploads-api-openapi.yml
  format: yaml
  label: Todoist Uploads API
  slug: todoist-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-uploads-api-openapi.yml
- filename: todoist-workspace-api-openapi.yml
  format: yaml
  label: Todoist Workspace API
  slug: todoist-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-workspace-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:aws.ops@doist.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: todoist.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
  - zoom
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: todoist.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: developer.todoist.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: api.todoist.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Todoist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Todoist, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Todoist
provider_slug: todoist
slug: todoist-domain-security
source_filename: todoist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: todoist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.todoist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: false\n- host: api.todoist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: todoist.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:aws.ops@doist.com\"\n  - 0 issue \"amazon.com\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/todoist/security/todoist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Productivity
- Task
- To-Do
- Task Management
- Collaboration
---

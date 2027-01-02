---
api_specs:
- filename: hive-actions-api-openapi.yml
  format: yaml
  label: Hive Actions API
  slug: hive-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-actions-api-openapi.yml
- filename: hive-agile-sprints-api-openapi.yml
  format: yaml
  label: Hive Agile Sprints API
  slug: hive-agile-sprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-agile-sprints-api-openapi.yml
- filename: hive-dashboard-widgets-api-openapi.yml
  format: yaml
  label: Hive Dashboard Widgets API
  slug: hive-dashboard-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-dashboard-widgets-api-openapi.yml
- filename: hive-form-submissions-api-openapi.yml
  format: yaml
  label: Hive Form Submissions API
  slug: hive-form-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-form-submissions-api-openapi.yml
- filename: hive-messages-api-openapi.yml
  format: yaml
  label: Hive Messages API
  slug: hive-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-messages-api-openapi.yml
- filename: hive-projects-api-openapi.yml
  format: yaml
  label: Hive Projects API
  slug: hive-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-projects-api-openapi.yml
- filename: hive-resource-assignments-api-openapi.yml
  format: yaml
  label: Hive Resource Assignments API
  slug: hive-resource-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-resource-assignments-api-openapi.yml
- filename: hive-teams-api-openapi.yml
  format: yaml
  label: Hive Teams API
  slug: hive-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-teams-api-openapi.yml
- filename: hive-users-api-openapi.yml
  format: yaml
  label: Hive Users API
  slug: hive-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-users-api-openapi.yml
- filename: hive-webhooks-api-openapi.yml
  format: yaml
  label: Hive Webhooks API
  slug: hive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-webhooks-api-openapi.yml
- filename: hive-workflows-api-openapi.yml
  format: yaml
  label: Hive Workflows API
  slug: hive-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-workflows-api-openapi.yml
- filename: hive-workspaces-api-openapi.yml
  format: yaml
  label: Hive Workspaces API
  slug: hive-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hive/openapi/hive-workspaces-api-openapi.yml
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
  domain: hive.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: hive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:59:45 2027 GMT
  host: developers.hive.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: app.hive.com
  hsts: true
  hsts_max_age: 2592000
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
name: Hive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hive
provider_slug: hive
slug: hive-domain-security
source_filename: hive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.hive.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:59:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.hive.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: hive.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hive/security/hive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Task Management
- Team Collaboration
- Productivity
- Workflow Automation
- Time Tracking
---

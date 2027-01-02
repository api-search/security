---
api_specs:
- filename: guidecx-custom-fields-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Custom Fields API
  slug: guidecx-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-custom-fields-api-openapi.yml
- filename: guidecx-custom-merge-tags-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Custom Merge Tags API
  slug: guidecx-custom-merge-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-custom-merge-tags-api-openapi.yml
- filename: guidecx-milestones-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Milestones API
  slug: guidecx-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-milestones-api-openapi.yml
- filename: guidecx-notes-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Notes API
  slug: guidecx-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-notes-api-openapi.yml
- filename: guidecx-project-tags-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Project Tags API
  slug: guidecx-project-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-project-tags-api-openapi.yml
- filename: guidecx-projects-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Projects API
  slug: guidecx-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-projects-api-openapi.yml
- filename: guidecx-task-groups-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Task Groups API
  slug: guidecx-task-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-task-groups-api-openapi.yml
- filename: guidecx-task-tags-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Task Tags API
  slug: guidecx-task-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-task-tags-api-openapi.yml
- filename: guidecx-tasks-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Tasks API
  slug: guidecx-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-tasks-api-openapi.yml
- filename: guidecx-templates-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Templates API
  slug: guidecx-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-templates-api-openapi.yml
- filename: guidecx-time-management-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Time Management API
  slug: guidecx-time-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-time-management-api-openapi.yml
- filename: guidecx-users-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Users API
  slug: guidecx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-users-api-openapi.yml
- filename: guidecx-webhooks-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Webhooks API
  slug: guidecx-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: guidecx.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
  - slack
hosts:
- cert_expires: Jan 31 13:51:38 2027 GMT
  host: www.guidecx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.guidecx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GUIDEcx, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GUIDEcx, Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GUIDEcx, Inc.
provider_slug: guidecx
slug: guidecx-domain-security
source_filename: guidecx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guidecx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:51:38 2027 GMT\n  hsts: false\n- host: api.guidecx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: guidecx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guidecx/security/guidecx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Onboarding
- Software-as-a-Service
- CRM Integration
- Artificial Intelligence
- Project Management
---

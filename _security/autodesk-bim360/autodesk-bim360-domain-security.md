---
api_specs:
- filename: autodesk-bim360-account-users-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Account Users API
  slug: autodesk-bim360-account-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-account-users-api-openapi.yml
- filename: autodesk-bim360-business-units-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Business Units API
  slug: autodesk-bim360-business-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-business-units-api-openapi.yml
- filename: autodesk-bim360-companies-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Companies API
  slug: autodesk-bim360-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-companies-api-openapi.yml
- filename: autodesk-bim360-issue-attachments-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issue Attachments API
  slug: autodesk-bim360-issue-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issue-attachments-api-openapi.yml
- filename: autodesk-bim360-issue-attribute-definitions-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issue Attribute Definitions API
  slug: autodesk-bim360-issue-attribute-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issue-attribute-definitions-api-openapi.yml
- filename: autodesk-bim360-issue-attribute-mappings-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issue Attribute Mappings API
  slug: autodesk-bim360-issue-attribute-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issue-attribute-mappings-api-openapi.yml
- filename: autodesk-bim360-issue-comments-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issue Comments API
  slug: autodesk-bim360-issue-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issue-comments-api-openapi.yml
- filename: autodesk-bim360-issue-root-cause-categories-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issue Root Cause Categories API
  slug: autodesk-bim360-issue-root-cause-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issue-root-cause-categories-api-openapi.yml
- filename: autodesk-bim360-issue-types-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issue Types API
  slug: autodesk-bim360-issue-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issue-types-api-openapi.yml
- filename: autodesk-bim360-issues-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issues API
  slug: autodesk-bim360-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issues-api-openapi.yml
- filename: autodesk-bim360-issues-profile-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Issues Profile API
  slug: autodesk-bim360-issues-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-issues-profile-api-openapi.yml
- filename: autodesk-bim360-project-users-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Project Users API
  slug: autodesk-bim360-project-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-project-users-api-openapi.yml
- filename: autodesk-bim360-projects-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 Projects API
  slug: autodesk-bim360-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-projects-api-openapi.yml
- filename: autodesk-bim360-user-projects-api-openapi.yml
  format: yaml
  label: Autodesk BIM 360 User Projects API
  slug: autodesk-bim360-user-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autodesk-bim360/openapi/autodesk-bim360-user-projects-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: autodesk.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Feb 25 17:43:42 2027 GMT
  host: construction.autodesk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: aps.autodesk.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: developer.api.autodesk.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Autodesk BIM 360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autodesk BIM 360, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Autodesk BIM 360
provider_slug: autodesk-bim360
slug: autodesk-bim360-domain-security
source_filename: autodesk-bim360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: construction.autodesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:43:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aps.autodesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developer.api.autodesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: autodesk.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n\
  \  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autodesk-bim360/security/autodesk-bim360-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Construction
- Project Management
- BIM
- Document Management
- Field Management
- Issues Tracking
- Cost Management
- Model Coordination
- RFIs
- Checklists
---

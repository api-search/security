---
api_specs:
- filename: loopio-asynchronous-api-openapi.yml
  format: yaml
  label: Loopio Asynchronous API
  slug: loopio-asynchronous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-asynchronous-api-openapi.yml
- filename: loopio-crm-api-openapi.yml
  format: yaml
  label: Loopio CRM API
  slug: loopio-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-crm-api-openapi.yml
- filename: loopio-custom-project-fields-api-openapi.yml
  format: yaml
  label: Loopio Custom Project Fields API
  slug: loopio-custom-project-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-custom-project-fields-api-openapi.yml
- filename: loopio-customers-api-openapi.yml
  format: yaml
  label: Loopio Customers API
  slug: loopio-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-customers-api-openapi.yml
- filename: loopio-files-api-openapi.yml
  format: yaml
  label: Loopio Files API
  slug: loopio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-files-api-openapi.yml
- filename: loopio-library-entries-api-openapi.yml
  format: yaml
  label: Loopio Library Entries API
  slug: loopio-library-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-library-entries-api-openapi.yml
- filename: loopio-merge-variables-api-openapi.yml
  format: yaml
  label: Loopio Merge Variables API
  slug: loopio-merge-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-merge-variables-api-openapi.yml
- filename: loopio-project-templates-api-openapi.yml
  format: yaml
  label: Loopio Project Templates API
  slug: loopio-project-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-project-templates-api-openapi.yml
- filename: loopio-projects-api-openapi.yml
  format: yaml
  label: Loopio Projects API
  slug: loopio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-projects-api-openapi.yml
- filename: loopio-roles-api-openapi.yml
  format: yaml
  label: Loopio Roles API
  slug: loopio-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-roles-api-openapi.yml
- filename: loopio-stacks-api-openapi.yml
  format: yaml
  label: Loopio Stacks API
  slug: loopio-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-stacks-api-openapi.yml
- filename: loopio-tags-api-openapi.yml
  format: yaml
  label: Loopio Tags API
  slug: loopio-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-tags-api-openapi.yml
- filename: loopio-teams-api-openapi.yml
  format: yaml
  label: Loopio Teams API
  slug: loopio-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-teams-api-openapi.yml
- filename: loopio-users-api-openapi.yml
  format: yaml
  label: Loopio Users API
  slug: loopio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-users-api-openapi.yml
- filename: loopio-webhooks-api-openapi.yml
  format: yaml
  label: Loopio Webhooks API
  slug: loopio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopio/openapi/loopio-webhooks-api-openapi.yml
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
  domain: loopio.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  5 21:49:45 2027 GMT
  host: loopio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: developer.loopio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: api.loopio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Loopio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loopio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Loopio
provider_slug: loopio
slug: loopio-domain-security
source_filename: loopio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 21:49:45 2027 GMT\n  hsts: false\n- host: developer.loopio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\n- host: api.loopio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: loopio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopio/security/loopio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- RFP
- Proposals
- Response Management
- Content Library
- Sales Enablement
- Questionnaire
- Compliance
- Collaboration
- Documents
- Webhook
- Software-as-a-Service
---

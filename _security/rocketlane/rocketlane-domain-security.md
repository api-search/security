---
api_specs:
- filename: rocketlane-comments-api-openapi.yml
  format: yaml
  label: Rocketlane Comments API
  slug: rocketlane-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-comments-api-openapi.yml
- filename: rocketlane-conversations-api-openapi.yml
  format: yaml
  label: Rocketlane Conversations API
  slug: rocketlane-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-conversations-api-openapi.yml
- filename: rocketlane-fields-api-openapi.yml
  format: yaml
  label: Rocketlane Fields API
  slug: rocketlane-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-fields-api-openapi.yml
- filename: rocketlane-invoices-api-openapi.yml
  format: yaml
  label: Rocketlane Invoices API
  slug: rocketlane-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-invoices-api-openapi.yml
- filename: rocketlane-phases-api-openapi.yml
  format: yaml
  label: Rocketlane Phases API
  slug: rocketlane-phases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-phases-api-openapi.yml
- filename: rocketlane-projects-api-openapi.yml
  format: yaml
  label: Rocketlane Projects API
  slug: rocketlane-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-projects-api-openapi.yml
- filename: rocketlane-resource-allocations-api-openapi.yml
  format: yaml
  label: Rocketlane Resource Allocations API
  slug: rocketlane-resource-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-resource-allocations-api-openapi.yml
- filename: rocketlane-space-documents-api-openapi.yml
  format: yaml
  label: Rocketlane Space Documents API
  slug: rocketlane-space-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-space-documents-api-openapi.yml
- filename: rocketlane-spaces-api-openapi.yml
  format: yaml
  label: Rocketlane Spaces API
  slug: rocketlane-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-spaces-api-openapi.yml
- filename: rocketlane-tasks-api-openapi.yml
  format: yaml
  label: Rocketlane Tasks API
  slug: rocketlane-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-tasks-api-openapi.yml
- filename: rocketlane-time-offs-api-openapi.yml
  format: yaml
  label: Rocketlane Time-Offs API
  slug: rocketlane-time-offs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-time-offs-api-openapi.yml
- filename: rocketlane-time-tracking-api-openapi.yml
  format: yaml
  label: Rocketlane Time Tracking API
  slug: rocketlane-time-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-time-tracking-api-openapi.yml
- filename: rocketlane-users-api-openapi.yml
  format: yaml
  label: Rocketlane Users API
  slug: rocketlane-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-users-api-openapi.yml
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
  domain: rocketlane.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - docusign
  - google
  - hubspot
  - microsoft
  - notion
  - zoom
hosts:
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: rocketlane.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 16:15:31 2027 GMT
  host: developer.rocketlane.com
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
- cert_expires: Jun  9 07:59:16 2027 GMT
  host: api.rocketlane.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rocketlane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rocketlane, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rocketlane
provider_slug: rocketlane
slug: rocketlane-domain-security
source_filename: rocketlane-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rocketlane.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.rocketlane.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:15:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rocketlane.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 07:59:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rocketlane.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  -\
  \ notion\n  - zoom\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rocketlane/security/rocketlane-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Professional Services Automation
- Project Management
- Customer Onboarding
- Resource Management
- Time Tracking
- PSA
- Software-as-a-Service
---

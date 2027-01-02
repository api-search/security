---
api_specs:
- filename: conductor-admin-api-openapi.yml
  format: yaml
  label: Conductor Admin API
  slug: conductor-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor/openapi/conductor-admin-api-openapi.yml
- filename: conductor-event-api-openapi.yml
  format: yaml
  label: Conductor Event API
  slug: conductor-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor/openapi/conductor-event-api-openapi.yml
- filename: conductor-metadata-task-api-openapi.yml
  format: yaml
  label: Conductor Metadata - Task API
  slug: conductor-metadata-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor/openapi/conductor-metadata-task-api-openapi.yml
- filename: conductor-metadata-workflow-api-openapi.yml
  format: yaml
  label: Conductor Metadata - Workflow API
  slug: conductor-metadata-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor/openapi/conductor-metadata-workflow-api-openapi.yml
- filename: conductor-task-api-openapi.yml
  format: yaml
  label: Conductor Task API
  slug: conductor-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor/openapi/conductor-task-api-openapi.yml
- filename: conductor-workflow-api-openapi.yml
  format: yaml
  label: Conductor Workflow API
  slug: conductor-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor/openapi/conductor-workflow-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orkes.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: play.orkes.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Conductor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conductor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Conductor
provider_slug: conductor
slug: conductor-domain-security
source_filename: conductor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: play.orkes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: orkes.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conductor/security/conductor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Orchestration
- States
- Task
- Workflows
---

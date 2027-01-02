---
api_specs:
- filename: workboard-activity-action-items-api-openapi.yml
  format: yaml
  label: WorkBoard Activity (Action Items) API
  slug: workboard-activity-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-activity-action-items-api-openapi.yml
- filename: workboard-custom-attributes-api-openapi.yml
  format: yaml
  label: WorkBoard Custom Attributes API
  slug: workboard-custom-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-custom-attributes-api-openapi.yml
- filename: workboard-goal-objective-api-openapi.yml
  format: yaml
  label: WorkBoard Goal (Objective) API
  slug: workboard-goal-objective-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-goal-objective-api-openapi.yml
- filename: workboard-metric-key-result-api-openapi.yml
  format: yaml
  label: WorkBoard Metric (Key Result) API
  slug: workboard-metric-key-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-metric-key-result-api-openapi.yml
- filename: workboard-tags-api-openapi.yml
  format: yaml
  label: WorkBoard Tags API
  slug: workboard-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-tags-api-openapi.yml
- filename: workboard-team-api-openapi.yml
  format: yaml
  label: WorkBoard Team API
  slug: workboard-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-team-api-openapi.yml
- filename: workboard-user-api-openapi.yml
  format: yaml
  label: WorkBoard User API
  slug: workboard-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-user-api-openapi.yml
- filename: workboard-user-goals-user-objectives-api-openapi.yml
  format: yaml
  label: WorkBoard User Goals (User Objectives) API
  slug: workboard-user-goals-user-objectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-user-goals-user-objectives-api-openapi.yml
- filename: workboard-webhook-api-openapi.yml
  format: yaml
  label: WorkBoard Webhook API
  slug: workboard-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-webhook-api-openapi.yml
- filename: workboard-workstream-api-openapi.yml
  format: yaml
  label: WorkBoard Workstream API
  slug: workboard-workstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-workstream-api-openapi.yml
- filename: workboard-data-stream-api-openapi.yml
  format: yaml
  label: WorkBoard Data Stream API
  slug: workboard-data-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workboard/openapi/workboard-data-stream-api-openapi.yml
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
  domain: myworkboard.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 16:57:26 2027 GMT
  host: support.myworkboard.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 19:18:56 2027 GMT
  host: myworkboard.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 11 19:18:56 2027 GMT
  host: apidocs.myworkboard.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WorkBoard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WorkBoard, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WorkBoard
provider_slug: workboard
slug: workboard-domain-security
source_filename: workboard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: support.myworkboard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:57:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: myworkboard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:18:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: apidocs.myworkboard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:18:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: myworkboard.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workboard/security/workboard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- OKRs
- Strategy Execution
- Goals
- Key Results
- Enterprise
- AI Agents
- Performance Management
- Strategic Portfolio Management
---

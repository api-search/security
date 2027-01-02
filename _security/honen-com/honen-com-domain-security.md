---
api_specs:
- filename: honen-com-agents-api-openapi.yml
  format: yaml
  label: Honen Agents API
  slug: honen-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-agents-api-openapi.yml
- filename: honen-com-analytics-api-openapi.yml
  format: yaml
  label: Honen Analytics API
  slug: honen-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-analytics-api-openapi.yml
- filename: honen-com-assignments-api-openapi.yml
  format: yaml
  label: Honen Assignments API
  slug: honen-com-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-assignments-api-openapi.yml
- filename: honen-com-course-editor-api-openapi.yml
  format: yaml
  label: Honen Course Editor API
  slug: honen-com-course-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-course-editor-api-openapi.yml
- filename: honen-com-courses-api-openapi.yml
  format: yaml
  label: Honen Courses API
  slug: honen-com-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-courses-api-openapi.yml
- filename: honen-com-explore-api-openapi.yml
  format: yaml
  label: Honen Explore API
  slug: honen-com-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-explore-api-openapi.yml
- filename: honen-com-groups-api-openapi.yml
  format: yaml
  label: Honen Groups API
  slug: honen-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-groups-api-openapi.yml
- filename: honen-com-invites-api-openapi.yml
  format: yaml
  label: Honen Invites API
  slug: honen-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-invites-api-openapi.yml
- filename: honen-com-kb-api-openapi.yml
  format: yaml
  label: Honen Kb API
  slug: honen-com-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-kb-api-openapi.yml
- filename: honen-com-learning-api-openapi.yml
  format: yaml
  label: Honen Learning API
  slug: honen-com-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-learning-api-openapi.yml
- filename: honen-com-members-api-openapi.yml
  format: yaml
  label: Honen Members API
  slug: honen-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-members-api-openapi.yml
- filename: honen-com-performance-api-openapi.yml
  format: yaml
  label: Honen Performance API
  slug: honen-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-performance-api-openapi.yml
- filename: honen-com-workspace-api-openapi.yml
  format: yaml
  label: Honen Workspace API
  slug: honen-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-workspace-api-openapi.yml
- filename: honen-com-workspace-assistant-api-openapi.yml
  format: yaml
  label: Honen Workspace Assistant API
  slug: honen-com-workspace-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honen-com/openapi/honen-com-workspace-assistant-api-openapi.yml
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
  domain: honen.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 05:04:58 2027 GMT
  host: honen.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Honen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Honen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Honen
provider_slug: honen-com
slug: honen-com-domain-security
source_filename: honen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: honen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 05:04:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: honen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/honen-com/security/honen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Course Authoring
- Workforce Training
---

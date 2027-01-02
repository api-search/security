---
api_specs:
- filename: loopgantt-com-gantt-api-openapi.yml
  format: yaml
  label: LoopGantt Gantt API
  slug: loopgantt-com-gantt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-gantt-api-openapi.yml
- filename: loopgantt-com-links-api-openapi.yml
  format: yaml
  label: LoopGantt Links API
  slug: loopgantt-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-links-api-openapi.yml
- filename: loopgantt-com-me-api-openapi.yml
  format: yaml
  label: LoopGantt Me API
  slug: loopgantt-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-me-api-openapi.yml
- filename: loopgantt-com-meetings-api-openapi.yml
  format: yaml
  label: LoopGantt Meetings API
  slug: loopgantt-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-meetings-api-openapi.yml
- filename: loopgantt-com-projects-api-openapi.yml
  format: yaml
  label: LoopGantt Projects API
  slug: loopgantt-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-projects-api-openapi.yml
- filename: loopgantt-com-schedule-api-openapi.yml
  format: yaml
  label: LoopGantt Schedule API
  slug: loopgantt-com-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-schedule-api-openapi.yml
- filename: loopgantt-com-tasks-api-openapi.yml
  format: yaml
  label: LoopGantt Tasks API
  slug: loopgantt-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-tasks-api-openapi.yml
- filename: loopgantt-com-templates-api-openapi.yml
  format: yaml
  label: LoopGantt Templates API
  slug: loopgantt-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-templates-api-openapi.yml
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
  domain: loopgantt.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb  4 17:10:19 2027 GMT
  host: loopgantt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LoopGantt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoopGantt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: LoopGantt
provider_slug: loopgantt-com
slug: loopgantt-com-domain-security
source_filename: loopgantt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopgantt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:10:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: loopgantt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopgantt-com/security/loopgantt-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Artificial Intelligence
- Gantt Chart
- Scheduling
- Software-as-a-Service
---

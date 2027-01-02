---
api_specs:
- filename: blue-prism-calendars-api-openapi.yml
  format: yaml
  label: Blue Prism Calendars API
  slug: blue-prism-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-calendars-api-openapi.yml
- filename: blue-prism-dashboards-api-openapi.yml
  format: yaml
  label: Blue Prism Dashboards API
  slug: blue-prism-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-dashboards-api-openapi.yml
- filename: blue-prism-encryption-schemes-api-openapi.yml
  format: yaml
  label: Blue Prism Encryption Schemes API
  slug: blue-prism-encryption-schemes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-encryption-schemes-api-openapi.yml
- filename: blue-prism-environment-variables-api-openapi.yml
  format: yaml
  label: Blue Prism Environment Variables API
  slug: blue-prism-environment-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-environment-variables-api-openapi.yml
- filename: blue-prism-health-api-openapi.yml
  format: yaml
  label: Blue Prism Health API
  slug: blue-prism-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-health-api-openapi.yml
- filename: blue-prism-licenses-api-openapi.yml
  format: yaml
  label: Blue Prism Licenses API
  slug: blue-prism-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-licenses-api-openapi.yml
- filename: blue-prism-pools-api-openapi.yml
  format: yaml
  label: Blue Prism Pools API
  slug: blue-prism-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-pools-api-openapi.yml
- filename: blue-prism-processes-api-openapi.yml
  format: yaml
  label: Blue Prism Processes API
  slug: blue-prism-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-processes-api-openapi.yml
- filename: blue-prism-resources-api-openapi.yml
  format: yaml
  label: Blue Prism Resources API
  slug: blue-prism-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-resources-api-openapi.yml
- filename: blue-prism-schedulelogs-api-openapi.yml
  format: yaml
  label: Blue Prism Schedule Logs API
  slug: blue-prism-schedulelogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-schedulelogs-api-openapi.yml
- filename: blue-prism-schedules-api-openapi.yml
  format: yaml
  label: Blue Prism Schedules API
  slug: blue-prism-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-schedules-api-openapi.yml
- filename: blue-prism-sessions-api-openapi.yml
  format: yaml
  label: Blue Prism Sessions API
  slug: blue-prism-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-sessions-api-openapi.yml
- filename: blue-prism-subscriptions-api-openapi.yml
  format: yaml
  label: Blue Prism Subscriptions API
  slug: blue-prism-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-subscriptions-api-openapi.yml
- filename: blue-prism-user-api-openapi.yml
  format: yaml
  label: Blue Prism User API
  slug: blue-prism-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-user-api-openapi.yml
- filename: blue-prism-work-queue-groups-api-openapi.yml
  format: yaml
  label: Blue Prism Work Queue Groups API
  slug: blue-prism-work-queue-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-work-queue-groups-api-openapi.yml
- filename: blue-prism-work-queues-api-openapi.yml
  format: yaml
  label: Blue Prism Work Queues API
  slug: blue-prism-work-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-work-queues-api-openapi.yml
- filename: blue-prism-timezones-api-openapi.yml
  format: yaml
  label: Blue Prism Timezones API
  slug: blue-prism-timezones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-prism/openapi/blue-prism-timezones-api-openapi.yml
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
  domain: blueprism.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar  1 16:48:23 2027 GMT
  host: www.blueprism.com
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
- cert_expires: Jan 25 14:31:36 2027 GMT
  host: documentation.blueprism.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blue Prism Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Prism, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blue Prism
provider_slug: blue-prism
slug: blue-prism-domain-security
source_filename: blue-prism-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blueprism.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:48:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: documentation.blueprism.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:31:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: blueprism.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blue-prism/security/blue-prism-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Automation
- RPA
- Intelligent Automation
- Business Process Management
- Process Orchestration
- AI Agents
- Workflow Automation
- Enterprise Software
---

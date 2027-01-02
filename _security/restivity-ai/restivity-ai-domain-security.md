---
api_specs:
- filename: restivity-ai-comments-api-openapi.yml
  format: yaml
  label: Restivity Comments API
  slug: restivity-ai-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-comments-api-openapi.yml
- filename: restivity-ai-focus-api-openapi.yml
  format: yaml
  label: Restivity Focus API
  slug: restivity-ai-focus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-focus-api-openapi.yml
- filename: restivity-ai-pomodoro-api-openapi.yml
  format: yaml
  label: Restivity Pomodoro API
  slug: restivity-ai-pomodoro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-pomodoro-api-openapi.yml
- filename: restivity-ai-profile-api-openapi.yml
  format: yaml
  label: Restivity Profile API
  slug: restivity-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-profile-api-openapi.yml
- filename: restivity-ai-projects-api-openapi.yml
  format: yaml
  label: Restivity Projects API
  slug: restivity-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-projects-api-openapi.yml
- filename: restivity-ai-public-api-openapi.yml
  format: yaml
  label: Restivity Public API
  slug: restivity-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-public-api-openapi.yml
- filename: restivity-ai-tags-api-openapi.yml
  format: yaml
  label: Restivity Tags API
  slug: restivity-ai-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-tags-api-openapi.yml
- filename: restivity-ai-tasks-api-openapi.yml
  format: yaml
  label: Restivity Tasks API
  slug: restivity-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-tasks-api-openapi.yml
- filename: restivity-ai-teams-api-openapi.yml
  format: yaml
  label: Restivity Teams API
  slug: restivity-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-teams-api-openapi.yml
- filename: restivity-ai-work-sessions-api-openapi.yml
  format: yaml
  label: Restivity Work Sessions API
  slug: restivity-ai-work-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-work-sessions-api-openapi.yml
- filename: restivity-ai-workspaces-api-openapi.yml
  format: yaml
  label: Restivity Workspaces API
  slug: restivity-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: restivity.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: restivity.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 15:43:50 2027 GMT
  host: restivity.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Restivity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Restivity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Restivity
provider_slug: restivity-ai
slug: restivity-ai-domain-security
source_filename: restivity-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: restivity.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:43:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: restivity.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: restivity.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/restivity-ai/security/restivity-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Productivity
- Artificial Intelligence
- Task Management
- Time Tracking
- Invoicing
---

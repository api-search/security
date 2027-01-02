---
api_specs:
- filename: reload-channels-api-openapi.yml
  format: yaml
  label: Reload Channels API
  slug: reload-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-channels-api-openapi.yml
- filename: reload-files-api-openapi.yml
  format: yaml
  label: Reload Files API
  slug: reload-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-files-api-openapi.yml
- filename: reload-memory-api-openapi.yml
  format: yaml
  label: Reload Memory API
  slug: reload-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-memory-api-openapi.yml
- filename: reload-messages-api-openapi.yml
  format: yaml
  label: Reload Messages API
  slug: reload-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-messages-api-openapi.yml
- filename: reload-tasks-api-openapi.yml
  format: yaml
  label: Reload Tasks API
  slug: reload-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-tasks-api-openapi.yml
- filename: reload-workspace-api-openapi.yml
  format: yaml
  label: Reload Workspace API
  slug: reload-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reload.team
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reload.chat
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 23:38:25 2027 GMT
  host: reload.team
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 07:35:11 2027 GMT
  host: docs.reload.chat
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 07:35:11 2027 GMT
  host: api.reload.chat
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reload Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reload, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Reload
provider_slug: reload
slug: reload-domain-security
source_filename: reload-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reload.team\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:38:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: docs.reload.chat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:35:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.reload.chat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:35:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: reload.team\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: reload.chat\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reload/security/reload-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Orchestration
- Team Chat
- Collaboration
- Memory
- Context Graph
- MCP
- Developer Tools
- Task
- Productivity
---

---
api_specs:
- filename: sona8-analysis-runs-api-openapi.yml
  format: yaml
  label: Sona8 Analysis Runs API
  slug: sona8-analysis-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-analysis-runs-api-openapi.yml
- filename: sona8-employees-api-openapi.yml
  format: yaml
  label: Sona8 Employees API
  slug: sona8-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-employees-api-openapi.yml
- filename: sona8-interviews-api-openapi.yml
  format: yaml
  label: Sona8 Interviews API
  slug: sona8-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-interviews-api-openapi.yml
- filename: sona8-me-api-openapi.yml
  format: yaml
  label: Sona8 Me API
  slug: sona8-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-me-api-openapi.yml
- filename: sona8-observations-api-openapi.yml
  format: yaml
  label: Sona8 Observations API
  slug: sona8-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-observations-api-openapi.yml
- filename: sona8-opt-outs-api-openapi.yml
  format: yaml
  label: Sona8 Opt Outs API
  slug: sona8-opt-outs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-opt-outs-api-openapi.yml
- filename: sona8-organizations-api-openapi.yml
  format: yaml
  label: Sona8 Organizations API
  slug: sona8-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-organizations-api-openapi.yml
- filename: sona8-participants-api-openapi.yml
  format: yaml
  label: Sona8 Participants API
  slug: sona8-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-participants-api-openapi.yml
- filename: sona8-projects-api-openapi.yml
  format: yaml
  label: Sona8 Projects API
  slug: sona8-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-projects-api-openapi.yml
- filename: sona8-rehearsal-chats-api-openapi.yml
  format: yaml
  label: Sona8 Rehearsal Chats API
  slug: sona8-rehearsal-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-rehearsal-chats-api-openapi.yml
- filename: sona8-reports-api-openapi.yml
  format: yaml
  label: Sona8 Reports API
  slug: sona8-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-reports-api-openapi.yml
- filename: sona8-setup-chats-api-openapi.yml
  format: yaml
  label: Sona8 Setup Chats API
  slug: sona8-setup-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-setup-chats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sona8.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 17:31:36 2027 GMT
  host: sona8.com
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
name: Sona8 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sona8, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sona8
provider_slug: sona8
slug: sona8-domain-security
source_filename: sona8-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sona8.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:31:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sona8.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sona8/security/sona8-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Voice Interviews
- Employee Listening
- Organisational Research
- Process Mining
- Change Management
- HR Technology
- MCP
- Y Combinator
---

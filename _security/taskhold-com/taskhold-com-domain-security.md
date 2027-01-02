---
api_specs:
- filename: taskhold-com-account-api-openapi.yml
  format: yaml
  label: taskhold-com Account API
  slug: taskhold-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-account-api-openapi.yml
- filename: taskhold-com-events-api-openapi.yml
  format: yaml
  label: taskhold-com Events API
  slug: taskhold-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-events-api-openapi.yml
- filename: taskhold-com-import-api-openapi.yml
  format: yaml
  label: taskhold-com Import API
  slug: taskhold-com-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-import-api-openapi.yml
- filename: taskhold-com-labels-api-openapi.yml
  format: yaml
  label: taskhold-com Labels API
  slug: taskhold-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-labels-api-openapi.yml
- filename: taskhold-com-live-api-openapi.yml
  format: yaml
  label: taskhold-com Live API
  slug: taskhold-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-live-api-openapi.yml
- filename: taskhold-com-projects-api-openapi.yml
  format: yaml
  label: taskhold-com Projects API
  slug: taskhold-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-projects-api-openapi.yml
- filename: taskhold-com-repeats-api-openapi.yml
  format: yaml
  label: taskhold-com Repeats API
  slug: taskhold-com-repeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-repeats-api-openapi.yml
- filename: taskhold-com-summary-api-openapi.yml
  format: yaml
  label: taskhold-com Summary API
  slug: taskhold-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-summary-api-openapi.yml
- filename: taskhold-com-tasks-api-openapi.yml
  format: yaml
  label: taskhold-com Tasks API
  slug: taskhold-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taskhold.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 14:07:46 2027 GMT
  host: taskhold.com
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
name: taskhold-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for taskhold-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: taskhold-com
provider_slug: taskhold-com
slug: taskhold-com-domain-security
source_filename: taskhold-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskhold.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:07:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: taskhold.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskhold-com/security/taskhold-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Coding Agents
- MCP
- Developer Tools
---

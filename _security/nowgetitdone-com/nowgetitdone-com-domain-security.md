---
api_specs:
- filename: nowgetitdone-com-api-keys-api-openapi.yml
  format: yaml
  label: GetItDone API keys API
  slug: nowgetitdone-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-api-keys-api-openapi.yml
- filename: nowgetitdone-com-attachments-api-openapi.yml
  format: yaml
  label: GetItDone Attachments API
  slug: nowgetitdone-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-attachments-api-openapi.yml
- filename: nowgetitdone-com-daily-plan-api-openapi.yml
  format: yaml
  label: GetItDone Daily plan API
  slug: nowgetitdone-com-daily-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-daily-plan-api-openapi.yml
- filename: nowgetitdone-com-members-api-openapi.yml
  format: yaml
  label: GetItDone Members API
  slug: nowgetitdone-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-members-api-openapi.yml
- filename: nowgetitdone-com-notes-api-openapi.yml
  format: yaml
  label: GetItDone Notes API
  slug: nowgetitdone-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-notes-api-openapi.yml
- filename: nowgetitdone-com-organizations-api-openapi.yml
  format: yaml
  label: GetItDone Organizations API
  slug: nowgetitdone-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-organizations-api-openapi.yml
- filename: nowgetitdone-com-projects-api-openapi.yml
  format: yaml
  label: GetItDone Projects API
  slug: nowgetitdone-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-projects-api-openapi.yml
- filename: nowgetitdone-com-task-dependencies-api-openapi.yml
  format: yaml
  label: GetItDone Task dependencies API
  slug: nowgetitdone-com-task-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-task-dependencies-api-openapi.yml
- filename: nowgetitdone-com-task-occurrences-api-openapi.yml
  format: yaml
  label: GetItDone Task occurrences API
  slug: nowgetitdone-com-task-occurrences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-task-occurrences-api-openapi.yml
- filename: nowgetitdone-com-tasks-api-openapi.yml
  format: yaml
  label: GetItDone Tasks API
  slug: nowgetitdone-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-tasks-api-openapi.yml
- filename: nowgetitdone-com-usage-api-openapi.yml
  format: yaml
  label: GetItDone Usage API
  slug: nowgetitdone-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-usage-api-openapi.yml
- filename: nowgetitdone-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: GetItDone Webhook endpoints API
  slug: nowgetitdone-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-webhook-endpoints-api-openapi.yml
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
  domain: nowgetitdone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  2 00:19:49 2027 GMT
  host: nowgetitdone.com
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
- cert_expires: Mar  2 00:19:49 2027 GMT
  host: app.nowgetitdone.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GetItDone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetItDone, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GetItDone
provider_slug: nowgetitdone-com
slug: nowgetitdone-com-domain-security
source_filename: nowgetitdone-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nowgetitdone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:19:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.nowgetitdone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:19:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nowgetitdone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nowgetitdone-com/security/nowgetitdone-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Task Management
- Collaboration
- Productivity
- Software-as-a-Service
---

---
api_specs:
- filename: fieldguide-comments-api-openapi.yml
  format: yaml
  label: Fieldguide Comments API
  slug: fieldguide-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-comments-api-openapi.yml
- filename: fieldguide-companies-api-openapi.yml
  format: yaml
  label: Fieldguide Companies API
  slug: fieldguide-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-companies-api-openapi.yml
- filename: fieldguide-controls-api-openapi.yml
  format: yaml
  label: Fieldguide Controls API
  slug: fieldguide-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-controls-api-openapi.yml
- filename: fieldguide-engagements-api-openapi.yml
  format: yaml
  label: Fieldguide Engagements API
  slug: fieldguide-engagements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-engagements-api-openapi.yml
- filename: fieldguide-files-api-openapi.yml
  format: yaml
  label: Fieldguide Files API
  slug: fieldguide-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-files-api-openapi.yml
- filename: fieldguide-insights-api-openapi.yml
  format: yaml
  label: Fieldguide Insights API
  slug: fieldguide-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-insights-api-openapi.yml
- filename: fieldguide-jobs-api-openapi.yml
  format: yaml
  label: Fieldguide Jobs API
  slug: fieldguide-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-jobs-api-openapi.yml
- filename: fieldguide-milestones-api-openapi.yml
  format: yaml
  label: Fieldguide Milestones API
  slug: fieldguide-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-milestones-api-openapi.yml
- filename: fieldguide-requests-api-openapi.yml
  format: yaml
  label: Fieldguide Requests API
  slug: fieldguide-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-requests-api-openapi.yml
- filename: fieldguide-sheet-columns-api-openapi.yml
  format: yaml
  label: Fieldguide Sheet Columns API
  slug: fieldguide-sheet-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-sheet-columns-api-openapi.yml
- filename: fieldguide-sheet-rows-api-openapi.yml
  format: yaml
  label: Fieldguide Sheet Rows API
  slug: fieldguide-sheet-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-sheet-rows-api-openapi.yml
- filename: fieldguide-sheets-api-openapi.yml
  format: yaml
  label: Fieldguide Sheets API
  slug: fieldguide-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-sheets-api-openapi.yml
- filename: fieldguide-users-api-openapi.yml
  format: yaml
  label: Fieldguide Users API
  slug: fieldguide-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-users-api-openapi.yml
- filename: fieldguide-webhooks-api-openapi.yml
  format: yaml
  label: Fieldguide Webhooks API
  slug: fieldguide-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-webhooks-api-openapi.yml
- filename: fieldguide-scopes-api-openapi.yml
  format: yaml
  label: Fieldguide Scopes API
  slug: fieldguide-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-scopes-api-openapi.yml
- filename: fieldguide-token-api-openapi.yml
  format: yaml
  label: Fieldguide Token API
  slug: fieldguide-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fieldguide.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar  3 17:03:23 2027 GMT
  host: www.fieldguide.io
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
- cert_expires: Mar  1 20:27:13 2027 GMT
  host: api.fieldguide.io
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Fieldguide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fieldguide, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fieldguide
provider_slug: fieldguide
slug: fieldguide-domain-security
source_filename: fieldguide-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fieldguide.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:03:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.fieldguide.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:27:13 2027 GMT\n  hsts: null\ndomains:\n- domain: fieldguide.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/fieldguide/security/fieldguide-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Audit
- Advisory
- Accounting
- Compliance
- Risk Management
- Engagement Management
- Artificial Intelligence
- Agents
- Webhook
---

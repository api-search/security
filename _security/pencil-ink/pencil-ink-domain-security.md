---
api_specs:
- filename: pencil-ink-agents-api-openapi.yml
  format: yaml
  label: Pencil Agents API
  slug: pencil-ink-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-agents-api-openapi.yml
- filename: pencil-ink-bugs-api-openapi.yml
  format: yaml
  label: Pencil Bugs API
  slug: pencil-ink-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-bugs-api-openapi.yml
- filename: pencil-ink-content-api-openapi.yml
  format: yaml
  label: Pencil Content API
  slug: pencil-ink-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-content-api-openapi.yml
- filename: pencil-ink-customers-api-openapi.yml
  format: yaml
  label: Pencil Customers API
  slug: pencil-ink-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-customers-api-openapi.yml
- filename: pencil-ink-discount-codes-api-openapi.yml
  format: yaml
  label: Pencil Discount codes API
  slug: pencil-ink-discount-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-discount-codes-api-openapi.yml
- filename: pencil-ink-feedback-api-openapi.yml
  format: yaml
  label: Pencil Feedback API
  slug: pencil-ink-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-feedback-api-openapi.yml
- filename: pencil-ink-files-api-openapi.yml
  format: yaml
  label: Pencil Files API
  slug: pencil-ink-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-files-api-openapi.yml
- filename: pencil-ink-ideas-api-openapi.yml
  format: yaml
  label: Pencil Ideas API
  slug: pencil-ink-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-ideas-api-openapi.yml
- filename: pencil-ink-meetings-api-openapi.yml
  format: yaml
  label: Pencil Meetings API
  slug: pencil-ink-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-meetings-api-openapi.yml
- filename: pencil-ink-phases-api-openapi.yml
  format: yaml
  label: Pencil Phases API
  slug: pencil-ink-phases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-phases-api-openapi.yml
- filename: pencil-ink-planning-api-openapi.yml
  format: yaml
  label: Pencil Planning API
  slug: pencil-ink-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-planning-api-openapi.yml
- filename: pencil-ink-products-api-openapi.yml
  format: yaml
  label: Pencil Products API
  slug: pencil-ink-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-products-api-openapi.yml
- filename: pencil-ink-projects-api-openapi.yml
  format: yaml
  label: Pencil Projects API
  slug: pencil-ink-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-projects-api-openapi.yml
- filename: pencil-ink-roadmap-api-openapi.yml
  format: yaml
  label: Pencil Roadmap API
  slug: pencil-ink-roadmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-roadmap-api-openapi.yml
- filename: pencil-ink-tasks-api-openapi.yml
  format: yaml
  label: Pencil Tasks API
  slug: pencil-ink-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pencil.ink
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Mar 16 07:18:52 2027 GMT
  host: pencil.ink
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 09:16:09 2027 GMT
  host: app.pencil.ink
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pencil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pencil, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pencil
provider_slug: pencil-ink
slug: pencil-ink-domain-security
source_filename: pencil-ink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pencil.ink\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 07:18:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.pencil.ink\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 09:16:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pencil.ink\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pencil-ink/security/pencil-ink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Collaboration
- Product Management
- Workspace
- Software-as-a-Service
---

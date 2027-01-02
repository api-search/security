---
api_specs:
- filename: hourtick-account-api-openapi.yml
  format: yaml
  label: Hourtick Account API
  slug: hourtick-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-account-api-openapi.yml
- filename: hourtick-agents-api-openapi.yml
  format: yaml
  label: Hourtick Agents API
  slug: hourtick-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-agents-api-openapi.yml
- filename: hourtick-billing-api-openapi.yml
  format: yaml
  label: Hourtick Billing API
  slug: hourtick-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-billing-api-openapi.yml
- filename: hourtick-catalog-api-openapi.yml
  format: yaml
  label: Hourtick Catalog API
  slug: hourtick-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-catalog-api-openapi.yml
- filename: hourtick-chat-api-openapi.yml
  format: yaml
  label: Hourtick Chat API
  slug: hourtick-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-chat-api-openapi.yml
- filename: hourtick-integrations-api-openapi.yml
  format: yaml
  label: Hourtick Integrations API
  slug: hourtick-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-integrations-api-openapi.yml
- filename: hourtick-invoices-api-openapi.yml
  format: yaml
  label: Hourtick Invoices API
  slug: hourtick-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-invoices-api-openapi.yml
- filename: hourtick-notes-and-files-api-openapi.yml
  format: yaml
  label: Hourtick Notes and files API
  slug: hourtick-notes-and-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-notes-and-files-api-openapi.yml
- filename: hourtick-reports-api-openapi.yml
  format: yaml
  label: Hourtick Reports API
  slug: hourtick-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-reports-api-openapi.yml
- filename: hourtick-tasks-api-openapi.yml
  format: yaml
  label: Hourtick Tasks API
  slug: hourtick-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-tasks-api-openapi.yml
- filename: hourtick-team-api-openapi.yml
  format: yaml
  label: Hourtick Team API
  slug: hourtick-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-team-api-openapi.yml
- filename: hourtick-time-api-openapi.yml
  format: yaml
  label: Hourtick Time API
  slug: hourtick-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-time-api-openapi.yml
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
  domain: hourtick.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 05:06:52 2027 GMT
  host: hourtick.com
  hsts: true
  hsts_max_age: 31536000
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
name: Hourtick Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hourtick, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hourtick
provider_slug: hourtick
slug: hourtick-domain-security
source_filename: hourtick-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hourtick.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 05:06:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hourtick.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hourtick/security/hourtick-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Collaboration
- Artificial Intelligence
- Time Tracking
- Project Management
---

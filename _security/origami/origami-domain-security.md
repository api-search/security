---
api_specs:
- filename: origami-account-api-openapi.yml
  format: yaml
  label: Origami Account API
  slug: origami-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-account-api-openapi.yml
- filename: origami-agents-api-openapi.yml
  format: yaml
  label: Origami Agents API
  slug: origami-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-agents-api-openapi.yml
- filename: origami-batches-api-openapi.yml
  format: yaml
  label: Origami Batches API
  slug: origami-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-batches-api-openapi.yml
- filename: origami-campaigns-api-openapi.yml
  format: yaml
  label: Origami Campaigns API
  slug: origami-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-campaigns-api-openapi.yml
- filename: origami-contacts-api-openapi.yml
  format: yaml
  label: Origami Contacts API
  slug: origami-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-contacts-api-openapi.yml
- filename: origami-content-api-openapi.yml
  format: yaml
  label: Origami Content API
  slug: origami-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-content-api-openapi.yml
- filename: origami-credits-api-openapi.yml
  format: yaml
  label: Origami Credits API
  slug: origami-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-credits-api-openapi.yml
- filename: origami-jobs-api-openapi.yml
  format: yaml
  label: Origami Jobs API
  slug: origami-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-jobs-api-openapi.yml
- filename: origami-leads-api-openapi.yml
  format: yaml
  label: Origami Leads API
  slug: origami-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-leads-api-openapi.yml
- filename: origami-projects-api-openapi.yml
  format: yaml
  label: Origami Projects API
  slug: origami-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-projects-api-openapi.yml
- filename: origami-rows-api-openapi.yml
  format: yaml
  label: Origami Rows API
  slug: origami-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-rows-api-openapi.yml
- filename: origami-runs-api-openapi.yml
  format: yaml
  label: Origami Runs API
  slug: origami-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-runs-api-openapi.yml
- filename: origami-scheduled-agents-api-openapi.yml
  format: yaml
  label: Origami Scheduled agents API
  slug: origami-scheduled-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-scheduled-agents-api-openapi.yml
- filename: origami-send-api-openapi.yml
  format: yaml
  label: Origami Send API
  slug: origami-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-send-api-openapi.yml
- filename: origami-senders-api-openapi.yml
  format: yaml
  label: Origami Senders API
  slug: origami-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-senders-api-openapi.yml
- filename: origami-sequences-api-openapi.yml
  format: yaml
  label: Origami Sequences API
  slug: origami-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-sequences-api-openapi.yml
- filename: origami-tables-api-openapi.yml
  format: yaml
  label: Origami Tables API
  slug: origami-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-tables-api-openapi.yml
- filename: origami-workspace-api-openapi.yml
  format: yaml
  label: Origami Workspace API
  slug: origami-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: origami.chat
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 15:30:28 2027 GMT
  host: origami.chat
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
name: Origami Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Origami, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Origami
provider_slug: origami
slug: origami-domain-security
source_filename: origami-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: origami.chat\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:30:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: origami.chat\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/origami/security/origami-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Sales Intelligence
- Lead Generation
- Outbound Sales
- Data Enrichment
- AI Agents
- Sales Engagement
- MCP
- Webhook
---

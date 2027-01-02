---
api_specs:
- filename: behavly-io-charts-api-openapi.yml
  format: yaml
  label: Behavly Charts API
  slug: behavly-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-charts-api-openapi.yml
- filename: behavly-io-contacts-patterns-api-openapi.yml
  format: yaml
  label: Behavly Contacts & patterns API
  slug: behavly-io-contacts-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-contacts-patterns-api-openapi.yml
- filename: behavly-io-insights-tracking-api-openapi.yml
  format: yaml
  label: Behavly Insights & tracking API
  slug: behavly-io-insights-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-insights-tracking-api-openapi.yml
- filename: behavly-io-one-time-campaigns-api-openapi.yml
  format: yaml
  label: Behavly One-time campaigns API
  slug: behavly-io-one-time-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-one-time-campaigns-api-openapi.yml
- filename: behavly-io-pattern-trigger-campaigns-triggers-api-openapi.yml
  format: yaml
  label: Behavly Pattern & Trigger Campaigns, triggers API
  slug: behavly-io-pattern-trigger-campaigns-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-pattern-trigger-campaigns-triggers-api-openapi.yml
- filename: behavly-io-senders-api-openapi.yml
  format: yaml
  label: Behavly Senders API
  slug: behavly-io-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-senders-api-openapi.yml
- filename: behavly-io-team-settings-api-openapi.yml
  format: yaml
  label: Behavly Team & settings API
  slug: behavly-io-team-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-team-settings-api-openapi.yml
- filename: behavly-io-templates-brand-api-openapi.yml
  format: yaml
  label: Behavly Templates & brand API
  slug: behavly-io-templates-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-templates-brand-api-openapi.yml
- filename: behavly-io-unibox-api-openapi.yml
  format: yaml
  label: Behavly Unibox API
  slug: behavly-io-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-unibox-api-openapi.yml
- filename: behavly-io-workspace-api-openapi.yml
  format: yaml
  label: Behavly Workspace API
  slug: behavly-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: behavly.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 12:28:55 2027 GMT
  host: behavly.io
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
name: Behavly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Behavly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Behavly
provider_slug: behavly-io
slug: behavly-io-domain-security
source_filename: behavly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: behavly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:28:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: behavly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/behavly-io/security/behavly-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Product Analytics
- Email Marketing
- Lifecycle Email
- Heatmaps
- Software-as-a-Service
- MCP
- AI Agents
---

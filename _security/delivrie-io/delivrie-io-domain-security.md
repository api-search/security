---
api_specs:
- filename: delivrie-io-ai-writing-api-openapi.yml
  format: yaml
  label: Delivrie AI writing API
  slug: delivrie-io-ai-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-ai-writing-api-openapi.yml
- filename: delivrie-io-api-keys-api-openapi.yml
  format: yaml
  label: Delivrie API keys API
  slug: delivrie-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-api-keys-api-openapi.yml
- filename: delivrie-io-automations-api-openapi.yml
  format: yaml
  label: Delivrie Automations API
  slug: delivrie-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-automations-api-openapi.yml
- filename: delivrie-io-broadcasts-api-openapi.yml
  format: yaml
  label: Delivrie Broadcasts API
  slug: delivrie-io-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-broadcasts-api-openapi.yml
- filename: delivrie-io-contacts-api-openapi.yml
  format: yaml
  label: Delivrie Contacts API
  slug: delivrie-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-contacts-api-openapi.yml
- filename: delivrie-io-domains-api-openapi.yml
  format: yaml
  label: Delivrie Domains API
  slug: delivrie-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-domains-api-openapi.yml
- filename: delivrie-io-emails-api-openapi.yml
  format: yaml
  label: Delivrie Emails API
  slug: delivrie-io-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-emails-api-openapi.yml
- filename: delivrie-io-events-api-openapi.yml
  format: yaml
  label: Delivrie Events API
  slug: delivrie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-events-api-openapi.yml
- filename: delivrie-io-inbox-api-openapi.yml
  format: yaml
  label: Delivrie Inbox API
  slug: delivrie-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-inbox-api-openapi.yml
- filename: delivrie-io-metrics-logs-api-openapi.yml
  format: yaml
  label: Delivrie Metrics & logs API
  slug: delivrie-io-metrics-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-metrics-logs-api-openapi.yml
- filename: delivrie-io-pods-api-openapi.yml
  format: yaml
  label: Delivrie Pods API
  slug: delivrie-io-pods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-pods-api-openapi.yml
- filename: delivrie-io-suppressions-api-openapi.yml
  format: yaml
  label: Delivrie Suppressions API
  slug: delivrie-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-suppressions-api-openapi.yml
- filename: delivrie-io-templates-api-openapi.yml
  format: yaml
  label: Delivrie Templates API
  slug: delivrie-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-templates-api-openapi.yml
- filename: delivrie-io-webhooks-api-openapi.yml
  format: yaml
  label: Delivrie Webhooks API
  slug: delivrie-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-webhooks-api-openapi.yml
- filename: delivrie-io-subaccounts-api-openapi.yml
  format: yaml
  label: Delivrie Subaccounts API
  slug: delivrie-io-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-subaccounts-api-openapi.yml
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
  domain: delivrie.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 01:37:02 2027 GMT
  host: delivrie.io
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
name: Delivrie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delivrie, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Delivrie
provider_slug: delivrie-io
slug: delivrie-io-domain-security
source_filename: delivrie-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: delivrie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:37:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: delivrie.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delivrie-io/security/delivrie-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email
- Transactional Email
- Email Marketing
- AI Agents
- MCP
- Inbox
- Webhook
- Developer Tools
- SMTP
---

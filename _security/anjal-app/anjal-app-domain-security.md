---
api_specs:
- filename: anjal-app-addresses-api-openapi.yml
  format: yaml
  label: Anjal Addresses API
  slug: anjal-app-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-addresses-api-openapi.yml
- filename: anjal-app-cadences-api-openapi.yml
  format: yaml
  label: Anjal Cadences API
  slug: anjal-app-cadences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-cadences-api-openapi.yml
- filename: anjal-app-domains-api-openapi.yml
  format: yaml
  label: Anjal Domains API
  slug: anjal-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-domains-api-openapi.yml
- filename: anjal-app-drafts-api-openapi.yml
  format: yaml
  label: Anjal Drafts API
  slug: anjal-app-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-drafts-api-openapi.yml
- filename: anjal-app-inboxes-api-openapi.yml
  format: yaml
  label: Anjal Inboxes API
  slug: anjal-app-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-inboxes-api-openapi.yml
- filename: anjal-app-linkedin-outreach-api-openapi.yml
  format: yaml
  label: Anjal LinkedIn — Outreach API
  slug: anjal-app-linkedin-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-linkedin-outreach-api-openapi.yml
- filename: anjal-app-linkedin-posts-api-openapi.yml
  format: yaml
  label: Anjal LinkedIn — Posts API
  slug: anjal-app-linkedin-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-linkedin-posts-api-openapi.yml
- filename: anjal-app-linkedin-searches-api-openapi.yml
  format: yaml
  label: Anjal LinkedIn — Searches API
  slug: anjal-app-linkedin-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-linkedin-searches-api-openapi.yml
- filename: anjal-app-linkedin-sessions-api-openapi.yml
  format: yaml
  label: Anjal LinkedIn — Sessions API
  slug: anjal-app-linkedin-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-linkedin-sessions-api-openapi.yml
- filename: anjal-app-linkedin-signals-api-openapi.yml
  format: yaml
  label: Anjal LinkedIn — Signals API
  slug: anjal-app-linkedin-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-linkedin-signals-api-openapi.yml
- filename: anjal-app-lists-api-openapi.yml
  format: yaml
  label: Anjal Lists API
  slug: anjal-app-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-lists-api-openapi.yml
- filename: anjal-app-messages-api-openapi.yml
  format: yaml
  label: Anjal Messages API
  slug: anjal-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-messages-api-openapi.yml
- filename: anjal-app-metrics-api-openapi.yml
  format: yaml
  label: Anjal Metrics API
  slug: anjal-app-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-metrics-api-openapi.yml
- filename: anjal-app-tenants-api-openapi.yml
  format: yaml
  label: Anjal Tenants API
  slug: anjal-app-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-tenants-api-openapi.yml
- filename: anjal-app-webhooks-api-openapi.yml
  format: yaml
  label: Anjal Webhooks API
  slug: anjal-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-webhooks-api-openapi.yml
- filename: anjal-app-websocket-api-openapi.yml
  format: yaml
  label: Anjal WebSocket API
  slug: anjal-app-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-websocket-api-openapi.yml
- filename: anjal-app-workspaces-api-openapi.yml
  format: yaml
  label: Anjal Workspaces API
  slug: anjal-app-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anjal-app/openapi/anjal-app-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: anjal.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 07:10:13 2027 GMT
  host: anjal.app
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
name: Anjal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anjal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Anjal
provider_slug: anjal-app
slug: anjal-app-domain-security
source_filename: anjal-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anjal.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:10:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: anjal.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anjal-app/security/anjal-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Artificial Intelligence
- Agents
- Software-as-a-Service
- Email API
---

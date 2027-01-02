---
api_specs:
- filename: onset-io-contributors-api-openapi.yml
  format: yaml
  label: Onset Contributors API
  slug: onset-io-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-contributors-api-openapi.yml
- filename: onset-io-incoming-webhooks-api-openapi.yml
  format: yaml
  label: Onset Incoming Webhooks API
  slug: onset-io-incoming-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-incoming-webhooks-api-openapi.yml
- filename: onset-io-labels-api-openapi.yml
  format: yaml
  label: Onset Labels API
  slug: onset-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-labels-api-openapi.yml
- filename: onset-io-milestones-api-openapi.yml
  format: yaml
  label: Onset Milestones API
  slug: onset-io-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-milestones-api-openapi.yml
- filename: onset-io-projects-api-openapi.yml
  format: yaml
  label: Onset Projects API
  slug: onset-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-projects-api-openapi.yml
- filename: onset-io-releases-api-openapi.yml
  format: yaml
  label: Onset Releases API
  slug: onset-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-releases-api-openapi.yml
- filename: onset-io-subscriber-lists-api-openapi.yml
  format: yaml
  label: Onset Subscriber Lists API
  slug: onset-io-subscriber-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-subscriber-lists-api-openapi.yml
- filename: onset-io-subscribers-api-openapi.yml
  format: yaml
  label: Onset Subscribers API
  slug: onset-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-subscribers-api-openapi.yml
- filename: onset-io-webhooks-api-openapi.yml
  format: yaml
  label: Onset Webhooks API
  slug: onset-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-webhooks-api-openapi.yml
- filename: onset-io-workspace-api-openapi.yml
  format: yaml
  label: Onset Workspace API
  slug: onset-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onset.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 09:20:00 2027 GMT
  host: onset.io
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
name: Onset Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Onset, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Onset
provider_slug: onset-io
slug: onset-io-domain-security
source_filename: onset-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onset.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:20:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: onset.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onset-io/security/onset-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Webhook
---

---
api_specs:
- filename: ozvi-io-account-api-openapi.yml
  format: yaml
  label: Ozvi Account API
  slug: ozvi-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-account-api-openapi.yml
- filename: ozvi-io-board-api-openapi.yml
  format: yaml
  label: Ozvi Board API
  slug: ozvi-io-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-board-api-openapi.yml
- filename: ozvi-io-changelog-api-openapi.yml
  format: yaml
  label: Ozvi Changelog API
  slug: ozvi-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-changelog-api-openapi.yml
- filename: ozvi-io-comments-api-openapi.yml
  format: yaml
  label: Ozvi Comments API
  slug: ozvi-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-comments-api-openapi.yml
- filename: ozvi-io-integrations-api-openapi.yml
  format: yaml
  label: Ozvi Integrations API
  slug: ozvi-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-integrations-api-openapi.yml
- filename: ozvi-io-items-api-openapi.yml
  format: yaml
  label: Ozvi Items API
  slug: ozvi-io-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-items-api-openapi.yml
- filename: ozvi-io-people-api-openapi.yml
  format: yaml
  label: Ozvi People API
  slug: ozvi-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-people-api-openapi.yml
- filename: ozvi-io-votes-api-openapi.yml
  format: yaml
  label: Ozvi Votes API
  slug: ozvi-io-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-votes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ozvi.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 19:20:10 2027 GMT
  host: ozvi.io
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
name: Ozvi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ozvi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ozvi
provider_slug: ozvi-io
slug: ozvi-io-domain-security
source_filename: ozvi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ozvi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:20:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ozvi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ozvi-io/security/ozvi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Feedback
- Bug Reporting
- Feature Requests
- Product Roadmap
- Changelog
- MCP
- Webhook
- Self-Hosted
---

---
api_specs:
- filename: dialect-blink-api-openapi.yml
  format: yaml
  label: Dialect Blink API
  slug: dialect-blink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-blink-api-openapi.yml
- filename: dialect-blink-data-table-api-openapi.yml
  format: yaml
  label: Dialect Blink Data Table API
  slug: dialect-blink-data-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-blink-data-table-api-openapi.yml
- filename: dialect-blink-lists-api-openapi.yml
  format: yaml
  label: Dialect Blink Lists API
  slug: dialect-blink-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-blink-lists-api-openapi.yml
- filename: dialect-blink-preview-api-openapi.yml
  format: yaml
  label: Dialect Blink Preview API
  slug: dialect-blink-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-blink-preview-api-openapi.yml
- filename: dialect-channels-api-openapi.yml
  format: yaml
  label: Dialect Channels API
  slug: dialect-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-channels-api-openapi.yml
- filename: dialect-inbox-api-openapi.yml
  format: yaml
  label: Dialect Inbox API
  slug: dialect-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-inbox-api-openapi.yml
- filename: dialect-markets-api-openapi.yml
  format: yaml
  label: Dialect Markets API
  slug: dialect-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-markets-api-openapi.yml
- filename: dialect-positions-api-openapi.yml
  format: yaml
  label: Dialect Positions API
  slug: dialect-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-positions-api-openapi.yml
- filename: dialect-send-api-openapi.yml
  format: yaml
  label: Dialect Send API
  slug: dialect-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialect/openapi/dialect-send-api-openapi.yml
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
  domain: dialect.to
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dial.to
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 15 23:39:35 2027 GMT
  host: www.dialect.to
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.dialect.to
  https: false
  https_record:
    present: false
- host: api.dial.to
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dialect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialect, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dialect
provider_slug: dialect
slug: dialect-domain-security
source_filename: dialect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dialect.to\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:39:35 2027 GMT\n  hsts: null\n- host: docs.dialect.to\n  https_record:\n    present: false\n  https: false\n- host: api.dial.to\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dialect.to\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dial.to\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialect/security/dialect-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Infrastructure
- Web3
- Blockchain
- Solana
- Notification
- Messaging
- Alerts
- DeFi
- Payments
- Agents
- MCP
---

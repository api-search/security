---
api_specs:
- filename: pulsefeed-dev-badge-api-openapi.yml
  format: yaml
  label: PulseFeed Badge API
  slug: pulsefeed-dev-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-badge-api-openapi.yml
- filename: pulsefeed-dev-changes-json-api-openapi.yml
  format: yaml
  label: PulseFeed Changes.json API
  slug: pulsefeed-dev-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-changes-json-api-openapi.yml
- filename: pulsefeed-dev-data-api-openapi.yml
  format: yaml
  label: PulseFeed Data API
  slug: pulsefeed-dev-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-data-api-openapi.yml
- filename: pulsefeed-dev-data-json-api-openapi.yml
  format: yaml
  label: PulseFeed Data.json API
  slug: pulsefeed-dev-data-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-data-json-api-openapi.yml
- filename: pulsefeed-dev-flow-api-openapi.yml
  format: yaml
  label: PulseFeed Flow API
  slug: pulsefeed-dev-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-flow-api-openapi.yml
- filename: pulsefeed-dev-incidents-json-api-openapi.yml
  format: yaml
  label: PulseFeed Incidents.json API
  slug: pulsefeed-dev-incidents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-incidents-json-api-openapi.yml
- filename: pulsefeed-dev-mcp-api-openapi.yml
  format: yaml
  label: PulseFeed MCP API
  slug: pulsefeed-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-mcp-api-openapi.yml
- filename: pulsefeed-dev-momentum-api-openapi.yml
  format: yaml
  label: PulseFeed Momentum API
  slug: pulsefeed-dev-momentum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-momentum-api-openapi.yml
- filename: pulsefeed-dev-pulse-api-openapi.yml
  format: yaml
  label: PulseFeed Pulse API
  slug: pulsefeed-dev-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-pulse-api-openapi.yml
- filename: pulsefeed-dev-reports-json-api-openapi.yml
  format: yaml
  label: PulseFeed Reports.json API
  slug: pulsefeed-dev-reports-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-reports-json-api-openapi.yml
- filename: pulsefeed-dev-status-json-api-openapi.yml
  format: yaml
  label: PulseFeed Status.json API
  slug: pulsefeed-dev-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-status-json-api-openapi.yml
- filename: pulsefeed-dev-trust-api-openapi.yml
  format: yaml
  label: PulseFeed Trust API
  slug: pulsefeed-dev-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-trust-api-openapi.yml
- filename: pulsefeed-dev-trust-score-json-api-openapi.yml
  format: yaml
  label: PulseFeed Trust Score.json API
  slug: pulsefeed-dev-trust-score-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-trust-score-json-api-openapi.yml
- filename: pulsefeed-dev-verify-api-openapi.yml
  format: yaml
  label: PulseFeed Verify API
  slug: pulsefeed-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-verify-api-openapi.yml
- filename: pulsefeed-dev-whales-api-openapi.yml
  format: yaml
  label: PulseFeed Whales API
  slug: pulsefeed-dev-whales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-whales-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pulsefeed.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 23:11:11 2027 GMT
  host: pulsefeed.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PulseFeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PulseFeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PulseFeed
provider_slug: pulsefeed-dev
slug: pulsefeed-dev-domain-security
source_filename: pulsefeed-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsefeed.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:11:11 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pulsefeed.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulsefeed-dev/security/pulsefeed-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Fintech
- Trust
- Artificial Intelligence
- Payments
- Security
---

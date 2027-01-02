---
api_specs:
- filename: spork-run-account-pricing-api-openapi.yml
  format: yaml
  label: Spork Account & Pricing API
  slug: spork-run-account-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-account-pricing-api-openapi.yml
- filename: spork-run-api-keys-api-openapi.yml
  format: yaml
  label: Spork API Keys API
  slug: spork-run-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-api-keys-api-openapi.yml
- filename: spork-run-billing-api-openapi.yml
  format: yaml
  label: Spork Billing API
  slug: spork-run-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-billing-api-openapi.yml
- filename: spork-run-jobs-api-openapi.yml
  format: yaml
  label: Spork Jobs API
  slug: spork-run-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-jobs-api-openapi.yml
- filename: spork-run-mcp-connections-api-openapi.yml
  format: yaml
  label: Spork MCP Connections API
  slug: spork-run-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-mcp-connections-api-openapi.yml
- filename: spork-run-system-api-openapi.yml
  format: yaml
  label: Spork System API
  slug: spork-run-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-system-api-openapi.yml
- filename: spork-run-team-api-openapi.yml
  format: yaml
  label: Spork Team API
  slug: spork-run-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-team-api-openapi.yml
- filename: spork-run-tools-api-openapi.yml
  format: yaml
  label: Spork Tools API
  slug: spork-run-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-tools-api-openapi.yml
- filename: spork-run-try-sandbox-api-openapi.yml
  format: yaml
  label: Spork Try Sandbox API
  slug: spork-run-try-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-try-sandbox-api-openapi.yml
- filename: spork-run-webhooks-api-openapi.yml
  format: yaml
  label: Spork Webhooks API
  slug: spork-run-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spork-run/openapi/spork-run-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spork.run
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 04:33:42 2027 GMT
  host: spork.run
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spork, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spork
provider_slug: spork-run
slug: spork-run-domain-security
source_filename: spork-run-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spork.run\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:33:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spork.run\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spork-run/security/spork-run-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Media
- Artificial Intelligence
---

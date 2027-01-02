---
api_specs:
- filename: phonekit-io-allowance-api-openapi.yml
  format: yaml
  label: Phonekit Allowance API
  slug: phonekit-io-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-allowance-api-openapi.yml
- filename: phonekit-io-deliveries-api-openapi.yml
  format: yaml
  label: Phonekit Deliveries API
  slug: phonekit-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-deliveries-api-openapi.yml
- filename: phonekit-io-inventory-api-openapi.yml
  format: yaml
  label: Phonekit Inventory API
  slug: phonekit-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-inventory-api-openapi.yml
- filename: phonekit-io-me-api-openapi.yml
  format: yaml
  label: Phonekit Me API
  slug: phonekit-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-me-api-openapi.yml
- filename: phonekit-io-members-api-openapi.yml
  format: yaml
  label: Phonekit Members API
  slug: phonekit-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-members-api-openapi.yml
- filename: phonekit-io-messages-api-openapi.yml
  format: yaml
  label: Phonekit Messages API
  slug: phonekit-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-messages-api-openapi.yml
- filename: phonekit-io-number-types-api-openapi.yml
  format: yaml
  label: Phonekit Number Types API
  slug: phonekit-io-number-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-number-types-api-openapi.yml
- filename: phonekit-io-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Numbers API
  slug: phonekit-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-numbers-api-openapi.yml
- filename: phonekit-io-operations-api-openapi.yml
  format: yaml
  label: Phonekit Operations API
  slug: phonekit-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-operations-api-openapi.yml
- filename: phonekit-io-product-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Product Numbers API
  slug: phonekit-io-product-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-product-numbers-api-openapi.yml
- filename: phonekit-io-sent-messages-api-openapi.yml
  format: yaml
  label: Phonekit Sent Messages API
  slug: phonekit-io-sent-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-sent-messages-api-openapi.yml
- filename: phonekit-io-webhooks-api-openapi.yml
  format: yaml
  label: Phonekit Webhooks API
  slug: phonekit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phonekit.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 00:55:11 2027 GMT
  host: phonekit.io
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
name: Phonekit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phonekit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Phonekit
provider_slug: phonekit-io
slug: phonekit-io-domain-security
source_filename: phonekit-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phonekit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:55:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: phonekit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phonekit-io/security/phonekit-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- SMS
- Phone Numbers
- Testing
- Two-Factor Authentication
- Verification Codes
- MCP
- Agents
- Webhook
---

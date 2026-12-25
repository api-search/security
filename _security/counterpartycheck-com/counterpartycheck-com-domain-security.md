---
api_specs:
- filename: counterpartycheck-com-account-api-openapi.yml
  format: yaml
  label: Counterparty Check Account API
  slug: counterpartycheck-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-account-api-openapi.yml
- filename: counterpartycheck-com-check-api-openapi.yml
  format: yaml
  label: Counterparty Check Check API
  slug: counterpartycheck-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-check-api-openapi.yml
- filename: counterpartycheck-com-mcp-api-openapi.yml
  format: yaml
  label: Counterparty Check MCP API
  slug: counterpartycheck-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-mcp-api-openapi.yml
- filename: counterpartycheck-com-pricing-api-openapi.yml
  format: yaml
  label: Counterparty Check Pricing API
  slug: counterpartycheck-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-pricing-api-openapi.yml
- filename: counterpartycheck-com-receipts-api-openapi.yml
  format: yaml
  label: Counterparty Check Receipts API
  slug: counterpartycheck-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-receipts-api-openapi.yml
- filename: counterpartycheck-com-screen-api-openapi.yml
  format: yaml
  label: Counterparty Check Screen API
  slug: counterpartycheck-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-screen-api-openapi.yml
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
  domain: counterpartycheck.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 14 20:53:54 2027 GMT
  host: counterpartycheck.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Counterparty Check Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Counterparty Check, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Counterparty Check
provider_slug: counterpartycheck-com
slug: counterpartycheck-com-domain-security
source_filename: counterpartycheck-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: counterpartycheck.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 20:53:54 2027 GMT\n  hsts: null\ndomains:\n- domain: counterpartycheck.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/counterpartycheck-com/security/counterpartycheck-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Payments
- Fraud Prevention
- Sanctions Screening
- Compliance
- AI Agents
- MCP
- x402
- Know Your Counterparty
---

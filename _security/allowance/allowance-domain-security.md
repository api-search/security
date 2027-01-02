---
api_specs:
- filename: allowance-mandates-api-openapi.yml
  format: yaml
  label: Allowance Mandates API
  slug: allowance-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allowance/openapi/allowance-mandates-api-openapi.yml
- filename: allowance-pricing-api-openapi.yml
  format: yaml
  label: Allowance Pricing API
  slug: allowance-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allowance/openapi/allowance-pricing-api-openapi.yml
- filename: allowance-status-api-openapi.yml
  format: yaml
  label: Allowance Status API
  slug: allowance-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allowance/openapi/allowance-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: useallowance.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 14:14:20 2027 GMT
  host: useallowance.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:54:29 2027 GMT
  host: api.useallowance.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Allowance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allowance, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Allowance
provider_slug: allowance
slug: allowance-domain-security
source_filename: allowance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useallowance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 14:14:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.useallowance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:54:29 2027 GMT\n  hsts: null\ndomains:\n- domain: useallowance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allowance/security/allowance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Agentic Payments
- AI Agents
- Virtual Cards
- Fintech
- MCP
- Consumer Trust
- Spending Controls
- AP2
---

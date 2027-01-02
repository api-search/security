---
api_specs:
- filename: sendafax-ai-coverage-api-openapi.yml
  format: yaml
  label: SendaFax.ai Coverage API
  slug: sendafax-ai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-coverage-api-openapi.yml
- filename: sendafax-ai-faxes-api-openapi.yml
  format: yaml
  label: SendaFax.ai Faxes API
  slug: sendafax-ai-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-faxes-api-openapi.yml
- filename: sendafax-ai-invoices-api-openapi.yml
  format: yaml
  label: SendaFax.ai Invoices API
  slug: sendafax-ai-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-invoices-api-openapi.yml
- filename: sendafax-ai-mcp-api-openapi.yml
  format: yaml
  label: SendaFax.ai MCP API
  slug: sendafax-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-mcp-api-openapi.yml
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
  domain: sendafax.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 17:34:14 2027 GMT
  host: sendafax.ai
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
name: SendaFax.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendaFax.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: SendaFax.ai
provider_slug: sendafax-ai
slug: sendafax-ai-domain-security
source_filename: sendafax-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendafax.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:34:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sendafax.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendafax-ai/security/sendafax-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fax
- Artificial Intelligence
- Payments
- Messaging
---

---
api_specs:
- filename: fluxapay-xyz-account-api-openapi.yml
  format: yaml
  label: FluxA Account API
  slug: fluxapay-xyz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-account-api-openapi.yml
- filename: fluxapay-xyz-agent-api-openapi.yml
  format: yaml
  label: FluxA Agent API
  slug: fluxapay-xyz-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-agent-api-openapi.yml
- filename: fluxapay-xyz-ask-api-openapi.yml
  format: yaml
  label: FluxA Ask API
  slug: fluxapay-xyz-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-ask-api-openapi.yml
- filename: fluxapay-xyz-discovery-api-openapi.yml
  format: yaml
  label: FluxA Discovery API
  slug: fluxapay-xyz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-discovery-api-openapi.yml
- filename: fluxapay-xyz-llm-api-openapi.yml
  format: yaml
  label: FluxA LLM API
  slug: fluxapay-xyz-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-llm-api-openapi.yml
- filename: fluxapay-xyz-mandates-api-openapi.yml
  format: yaml
  label: FluxA Mandates API
  slug: fluxapay-xyz-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-mandates-api-openapi.yml
- filename: fluxapay-xyz-mcp-api-openapi.yml
  format: yaml
  label: FluxA MCP API
  slug: fluxapay-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-mcp-api-openapi.yml
- filename: fluxapay-xyz-paid-apis-api-openapi.yml
  format: yaml
  label: FluxA Paid APIs API
  slug: fluxapay-xyz-paid-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-paid-apis-api-openapi.yml
- filename: fluxapay-xyz-payment-api-openapi.yml
  format: yaml
  label: FluxA Payment API
  slug: fluxapay-xyz-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payment-api-openapi.yml
- filename: fluxapay-xyz-payment-links-api-openapi.yml
  format: yaml
  label: FluxA Payment Links API
  slug: fluxapay-xyz-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payment-links-api-openapi.yml
- filename: fluxapay-xyz-payouts-api-openapi.yml
  format: yaml
  label: FluxA Payouts API
  slug: fluxapay-xyz-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payouts-api-openapi.yml
- filename: fluxapay-xyz-refresh-api-openapi.yml
  format: yaml
  label: FluxA Refresh API
  slug: fluxapay-xyz-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-refresh-api-openapi.yml
- filename: fluxapay-xyz-refundlink-api-openapi.yml
  format: yaml
  label: FluxA Refundlink API
  slug: fluxapay-xyz-refundlink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-refundlink-api-openapi.yml
- filename: fluxapay-xyz-register-api-openapi.yml
  format: yaml
  label: FluxA Register API
  slug: fluxapay-xyz-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-register-api-openapi.yml
- filename: fluxapay-xyz-verify-vc-api-openapi.yml
  format: yaml
  label: FluxA Verify Vc API
  slug: fluxapay-xyz-verify-vc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-verify-vc-api-openapi.yml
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
  domain: fluxapay.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 21:21:40 2027 GMT
  host: fluxapay.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 01:29:36 2027 GMT
  host: agentmarket.fluxapay.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 16:24:25 2027 GMT
  host: docs.fluxapay.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FluxA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FluxA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FluxA
provider_slug: fluxapay-xyz
slug: fluxapay-xyz-domain-security
source_filename: fluxapay-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fluxapay.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:21:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: agentmarket.fluxapay.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 01:29:36 2027 GMT\n  hsts: false\n- host: docs.fluxapay.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:24:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fluxapay.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluxapay-xyz/security/fluxapay-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Payments
- Artificial Intelligence
- Agents
- Infrastructure
---

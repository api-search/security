---
api_specs:
- filename: andesprotocol-com-agents-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Agents API
  slug: andesprotocol-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-agents-api-openapi.yml
- filename: andesprotocol-com-health-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Health API
  slug: andesprotocol-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-health-api-openapi.yml
- filename: andesprotocol-com-mandates-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Mandates API
  slug: andesprotocol-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-mandates-api-openapi.yml
- filename: andesprotocol-com-oauth-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) OAuth API
  slug: andesprotocol-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-oauth-api-openapi.yml
- filename: andesprotocol-com-organizations-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Organizations API
  slug: andesprotocol-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-organizations-api-openapi.yml
- filename: andesprotocol-com-receipts-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Receipts API
  slug: andesprotocol-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-receipts-api-openapi.yml
- filename: andesprotocol-com-review-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Review API
  slug: andesprotocol-com-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-review-api-openapi.yml
- filename: andesprotocol-com-verify-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Verify API
  slug: andesprotocol-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-verify-api-openapi.yml
- filename: andesprotocol-com-well-known-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) .well Known API
  slug: andesprotocol-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: andesprotocol.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 10:30:14 2027 GMT
  host: andesprotocol.com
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
name: Andes Protocol - Chilean issuers (CMF) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Andes Protocol - Chilean issuers (CMF), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Andes Protocol - Chilean issuers (CMF)
provider_slug: andesprotocol-com
slug: andesprotocol-com-domain-security
source_filename: andesprotocol-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: andesprotocol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:30:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: andesprotocol.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/andesprotocol-com/security/andesprotocol-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MCP
- Financial Regulators
- Chile
- Securities Issuers
- Public Procurement
- Corporate Data
- AI Agents
- OAuth
---

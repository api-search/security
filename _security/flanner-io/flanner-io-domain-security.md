---
api_specs:
- filename: flanner-io-audit-api-openapi.yml
  format: yaml
  label: Flanner Audit API
  slug: flanner-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-audit-api-openapi.yml
- filename: flanner-io-auth-api-openapi.yml
  format: yaml
  label: Flanner Auth API
  slug: flanner-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-auth-api-openapi.yml
- filename: flanner-io-billing-api-openapi.yml
  format: yaml
  label: Flanner Billing API
  slug: flanner-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-billing-api-openapi.yml
- filename: flanner-io-devices-api-openapi.yml
  format: yaml
  label: Flanner Devices API
  slug: flanner-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-devices-api-openapi.yml
- filename: flanner-io-entitlements-api-openapi.yml
  format: yaml
  label: Flanner Entitlements API
  slug: flanner-io-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-entitlements-api-openapi.yml
- filename: flanner-io-flanner-control-plane-api-openapi.yml
  format: yaml
  label: Flanner Flanner Control Plane API
  slug: flanner-io-flanner-control-plane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-flanner-control-plane-api-openapi.yml
- filename: flanner-io-health-api-openapi.yml
  format: yaml
  label: Flanner Health API
  slug: flanner-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-health-api-openapi.yml
- filename: flanner-io-invitations-api-openapi.yml
  format: yaml
  label: Flanner Invitations API
  slug: flanner-io-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-invitations-api-openapi.yml
- filename: flanner-io-members-api-openapi.yml
  format: yaml
  label: Flanner Members API
  slug: flanner-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-members-api-openapi.yml
- filename: flanner-io-privacy-api-openapi.yml
  format: yaml
  label: Flanner Privacy API
  slug: flanner-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-privacy-api-openapi.yml
- filename: flanner-io-relay-api-openapi.yml
  format: yaml
  label: Flanner Relay API
  slug: flanner-io-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-relay-api-openapi.yml
- filename: flanner-io-sign-in-api-openapi.yml
  format: yaml
  label: Flanner Sign In API
  slug: flanner-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-sign-in-api-openapi.yml
- filename: flanner-io-sign-out-api-openapi.yml
  format: yaml
  label: Flanner Sign Out API
  slug: flanner-io-sign-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-sign-out-api-openapi.yml
- filename: flanner-io-workspaces-api-openapi.yml
  format: yaml
  label: Flanner Workspaces API
  slug: flanner-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-workspaces-api-openapi.yml
- filename: flanner-io-signup-api-openapi.yml
  format: yaml
  label: Flanner Signup API
  slug: flanner-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-signup-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flanner.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 10:57:30 2027 GMT
  host: flanner.io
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
name: Flanner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flanner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Flanner
provider_slug: flanner-io
slug: flanner-io-domain-security
source_filename: flanner-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flanner.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 10:57:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flanner.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flanner-io/security/flanner-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- MCP
- Developer Tools
- Command Line Interface
- Open Source
- Claude Code
- Codex
- Plan Management
---

---
api_specs:
- filename: satledger-org-agents-api-openapi.yml
  format: yaml
  label: Satledger Agents API
  slug: satledger-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-agents-api-openapi.yml
- filename: satledger-org-commerce-api-openapi.yml
  format: yaml
  label: Satledger Commerce API
  slug: satledger-org-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-commerce-api-openapi.yml
- filename: satledger-org-discovery-api-openapi.yml
  format: yaml
  label: Satledger Discovery API
  slug: satledger-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-discovery-api-openapi.yml
- filename: satledger-org-health-api-openapi.yml
  format: yaml
  label: Satledger Health API
  slug: satledger-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-health-api-openapi.yml
- filename: satledger-org-tenants-api-openapi.yml
  format: yaml
  label: Satledger Tenants API
  slug: satledger-org-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-tenants-api-openapi.yml
- filename: satledger-org-usage-api-openapi.yml
  format: yaml
  label: Satledger Usage API
  slug: satledger-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-usage-api-openapi.yml
- filename: satledger-org-well-known-api-openapi.yml
  format: yaml
  label: Satledger .well Known API
  slug: satledger-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-well-known-api-openapi.yml
- filename: satledger-org-workspace-api-openapi.yml
  format: yaml
  label: Satledger Workspace API
  slug: satledger-org-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-workspace-api-openapi.yml
- filename: satledger-org-x402-api-openapi.yml
  format: yaml
  label: Satledger X402 API
  slug: satledger-org-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-x402-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: satledger.org
  spf: true
hosts:
- cert_expires: Jan 20 03:44:09 2027 GMT
  host: satledger.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Satledger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Satledger, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Satledger
provider_slug: satledger-org
slug: satledger-org-domain-security
source_filename: satledger-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: satledger.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 03:44:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: satledger.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/satledger-org/security/satledger-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Ledger
- Usage
- Verification
- Open Source
---

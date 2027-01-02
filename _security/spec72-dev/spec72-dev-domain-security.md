---
api_specs:
- filename: spec72-dev-discovery-api-openapi.yml
  format: yaml
  label: Spec72 Discovery API
  slug: spec72-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-discovery-api-openapi.yml
- filename: spec72-dev-orders-api-openapi.yml
  format: yaml
  label: Spec72 Orders API
  slug: spec72-dev-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-orders-api-openapi.yml
- filename: spec72-dev-pay-guard-api-openapi.yml
  format: yaml
  label: Spec72 Pay Guard API
  slug: spec72-dev-pay-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-pay-guard-api-openapi.yml
- filename: spec72-dev-receipts-api-openapi.yml
  format: yaml
  label: Spec72 Receipts API
  slug: spec72-dev-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-receipts-api-openapi.yml
- filename: spec72-dev-security-scanners-api-openapi.yml
  format: yaml
  label: Spec72 Security Scanners API
  slug: spec72-dev-security-scanners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-security-scanners-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spec72.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 04:46:39 2027 GMT
  host: spec72.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spec72 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spec72, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spec72
provider_slug: spec72-dev
slug: spec72-dev-domain-security
source_filename: spec72-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spec72.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:46:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spec72.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spec72-dev/security/spec72-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Security
- MCP
- x402
- Payments
- Web3
- Agentic Commerce
---

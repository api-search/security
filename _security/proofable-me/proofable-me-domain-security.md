---
api_specs:
- filename: proofable-me-agents-api-openapi.yml
  format: yaml
  label: Proofable Agents API
  slug: proofable-me-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-agents-api-openapi.yml
- filename: proofable-me-gates-api-openapi.yml
  format: yaml
  label: Proofable Gates API
  slug: proofable-me-gates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-gates-api-openapi.yml
- filename: proofable-me-health-api-openapi.yml
  format: yaml
  label: Proofable Health API
  slug: proofable-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-health-api-openapi.yml
- filename: proofable-me-payments-api-openapi.yml
  format: yaml
  label: Proofable Payments API
  slug: proofable-me-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-payments-api-openapi.yml
- filename: proofable-me-profile-api-openapi.yml
  format: yaml
  label: Proofable Profile API
  slug: proofable-me-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-profile-api-openapi.yml
- filename: proofable-me-proofs-api-openapi.yml
  format: yaml
  label: Proofable Proofs API
  slug: proofable-me-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-proofs-api-openapi.yml
- filename: proofable-me-verification-api-openapi.yml
  format: yaml
  label: Proofable Verification API
  slug: proofable-me-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-verification-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: proofable.me
  spf: true
hosts:
- cert_expires: Jan 18 09:07:09 2027 GMT
  host: proofable.me
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proofable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proofable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Proofable
provider_slug: proofable-me
slug: proofable-me-domain-security
source_filename: proofable-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proofable.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:07:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: proofable.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proofable-me/security/proofable-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Identity
- Authorization
- Proof Layer
---

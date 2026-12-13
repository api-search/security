---
api_specs:
- filename: quorum-dog-deliberation-api-openapi.yml
  format: yaml
  label: Quorum Deliberation API
  slug: quorum-dog-deliberation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-deliberation-api-openapi.yml
- filename: quorum-dog-discovery-api-openapi.yml
  format: yaml
  label: Quorum Discovery API
  slug: quorum-dog-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-discovery-api-openapi.yml
- filename: quorum-dog-modes-api-openapi.yml
  format: yaml
  label: Quorum Modes API
  slug: quorum-dog-modes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-modes-api-openapi.yml
- filename: quorum-dog-receipts-api-openapi.yml
  format: yaml
  label: Quorum Receipts API
  slug: quorum-dog-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-receipts-api-openapi.yml
- filename: quorum-dog-testing-api-openapi.yml
  format: yaml
  label: Quorum Testing API
  slug: quorum-dog-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-testing-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quorum.dog
  spf: true
hosts:
- cert_expires: Dec 24 09:56:07 2026 GMT
  host: quorum.dog
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quorum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quorum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quorum
provider_slug: quorum-dog
slug: quorum-dog-domain-security
source_filename: quorum-dog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quorum.dog\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 09:56:07 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quorum.dog\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quorum-dog/security/quorum-dog-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Deliberation
- Multi‑model AI
- Developer Tools
---

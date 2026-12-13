---
api_specs:
- filename: rozo-ai-discovery-api-openapi.yml
  format: yaml
  label: ROZO Discovery API
  slug: rozo-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-discovery-api-openapi.yml
- filename: rozo-ai-orders-api-openapi.yml
  format: yaml
  label: ROZO Orders API
  slug: rozo-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-orders-api-openapi.yml
- filename: rozo-ai-ownership-api-openapi.yml
  format: yaml
  label: ROZO Ownership API
  slug: rozo-ai-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-ownership-api-openapi.yml
- filename: rozo-ai-payments-api-openapi.yml
  format: yaml
  label: ROZO Payments API
  slug: rozo-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-payments-api-openapi.yml
- filename: rozo-ai-quotes-api-openapi.yml
  format: yaml
  label: ROZO Quotes API
  slug: rozo-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-quotes-api-openapi.yml
- filename: rozo-ai-stellar-signing-api-openapi.yml
  format: yaml
  label: ROZO Stellar signing API
  slug: rozo-ai-stellar-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-stellar-signing-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: rozo.ai
  spf: true
hosts:
- cert_expires: Feb 12 09:25:27 2027 GMT
  host: rozo.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ROZO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ROZO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ROZO
provider_slug: rozo-ai
slug: rozo-ai-domain-security
source_filename: rozo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rozo.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:25:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rozo.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rozo-ai/security/rozo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Crypto Payments
- AI Marketplace
- Stablecoins
- Payments Platform
---

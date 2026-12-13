---
api_specs:
- filename: ship-page-billing-api-openapi.yml
  format: yaml
  label: ship-page Billing API
  slug: ship-page-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-billing-api-openapi.yml
- filename: ship-page-config-api-openapi.yml
  format: yaml
  label: ship-page Config API
  slug: ship-page-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-config-api-openapi.yml
- filename: ship-page-deploy-api-openapi.yml
  format: yaml
  label: ship-page Deploy API
  slug: ship-page-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-deploy-api-openapi.yml
- filename: ship-page-domains-api-openapi.yml
  format: yaml
  label: ship-page Domains API
  slug: ship-page-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-domains-api-openapi.yml
- filename: ship-page-drops-api-openapi.yml
  format: yaml
  label: ship-page Drops API
  slug: ship-page-drops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-drops-api-openapi.yml
- filename: ship-page-keys-api-openapi.yml
  format: yaml
  label: ship-page Keys API
  slug: ship-page-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-keys-api-openapi.yml
- filename: ship-page-links-api-openapi.yml
  format: yaml
  label: ship-page Links API
  slug: ship-page-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-links-api-openapi.yml
- filename: ship-page-mcp-api-openapi.yml
  format: yaml
  label: ship-page MCP API
  slug: ship-page-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-mcp-api-openapi.yml
- filename: ship-page-ship-api-openapi.yml
  format: yaml
  label: ship-page Ship API
  slug: ship-page-ship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-ship-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: ship.page
  spf: true
hosts:
- cert_expires: Feb 20 18:53:16 2027 GMT
  host: ship.page
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ship-page Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ship-page, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ship-page
provider_slug: ship-page
slug: ship-page-domain-security
source_filename: ship-page-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ship.page\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:53:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ship.page\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ship-page/security/ship-page-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Static Hosting
- HTML Hosting
- API Deploy
- Pro Plan
---

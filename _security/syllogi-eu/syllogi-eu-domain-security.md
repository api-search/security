---
api_specs:
- filename: syllogi-eu-ai-api-openapi.yml
  format: yaml
  label: Syllogi AI API
  slug: syllogi-eu-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-ai-api-openapi.yml
- filename: syllogi-eu-alerts-api-openapi.yml
  format: yaml
  label: Syllogi Alerts API
  slug: syllogi-eu-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-alerts-api-openapi.yml
- filename: syllogi-eu-documents-api-openapi.yml
  format: yaml
  label: Syllogi Documents API
  slug: syllogi-eu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-documents-api-openapi.yml
- filename: syllogi-eu-search-api-openapi.yml
  format: yaml
  label: Syllogi Search API
  slug: syllogi-eu-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-search-api-openapi.yml
- filename: syllogi-eu-webhooks-api-openapi.yml
  format: yaml
  label: Syllogi Webhooks API
  slug: syllogi-eu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-webhooks-api-openapi.yml
- filename: syllogi-eu-easa-api-openapi.yml
  format: yaml
  label: Syllogi EASA API
  slug: syllogi-eu-easa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-easa-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: syllogi.eu
  spf: true
hosts:
- cert_expires: Jan 12 08:58:11 2027 GMT
  host: www.syllogi.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 12 10:48:10 2027 GMT
  host: api.syllogi.eu
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 16:28:18 2027 GMT
  host: mcp.syllogi.eu
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Syllogi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Syllogi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Syllogi
provider_slug: syllogi-eu
slug: syllogi-eu-domain-security
source_filename: syllogi-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.syllogi.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 08:58:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.syllogi.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 10:48:10 2027 GMT\n  hsts: null\n- host: mcp.syllogi.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:28:18 2027 GMT\n  hsts: null\ndomains:\n- domain: syllogi.eu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/syllogi-eu/security/syllogi-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- EU Law
- Legislation
- Search
- Webhook
- Company
- Legal Information
- Regulatory Change
- Aviation
- MCP
---

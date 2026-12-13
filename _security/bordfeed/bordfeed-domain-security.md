---
api_specs:
- filename: bordfeed-billing-api-openapi.yml
  format: yaml
  label: Bordfeed Billing API
  slug: bordfeed-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-billing-api-openapi.yml
- filename: bordfeed-companies-api-openapi.yml
  format: yaml
  label: Bordfeed Companies API
  slug: bordfeed-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-companies-api-openapi.yml
- filename: bordfeed-feeds-api-openapi.yml
  format: yaml
  label: Bordfeed Feeds API
  slug: bordfeed-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-feeds-api-openapi.yml
- filename: bordfeed-jobs-api-openapi.yml
  format: yaml
  label: Bordfeed Jobs API
  slug: bordfeed-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-jobs-api-openapi.yml
- filename: bordfeed-search-api-openapi.yml
  format: yaml
  label: Bordfeed Search API
  slug: bordfeed-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-search-api-openapi.yml
- filename: bordfeed-system-api-openapi.yml
  format: yaml
  label: Bordfeed System API
  slug: bordfeed-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-system-api-openapi.yml
- filename: bordfeed-templates-api-openapi.yml
  format: yaml
  label: Bordfeed Templates API
  slug: bordfeed-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-templates-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: bordfeed.com
  spf: true
hosts:
- cert_expires: Feb  8 10:12:48 2027 GMT
  host: bordfeed.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bordfeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bordfeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bordfeed
provider_slug: bordfeed
slug: bordfeed-domain-security
source_filename: bordfeed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bordfeed.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:12:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bordfeed.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bordfeed/security/bordfeed-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Data
- Recruiting
- Webhook
- MCP
---

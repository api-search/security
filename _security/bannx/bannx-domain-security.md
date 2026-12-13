---
api_specs:
- filename: bannx-brands-api-openapi.yml
  format: yaml
  label: Bannx Brands API
  slug: bannx-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-brands-api-openapi.yml
- filename: bannx-content-api-openapi.yml
  format: yaml
  label: Bannx Content API
  slug: bannx-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-content-api-openapi.yml
- filename: bannx-creatives-api-openapi.yml
  format: yaml
  label: Bannx Creatives API
  slug: bannx-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-creatives-api-openapi.yml
- filename: bannx-integrations-api-openapi.yml
  format: yaml
  label: Bannx Integrations API
  slug: bannx-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-integrations-api-openapi.yml
- filename: bannx-templates-api-openapi.yml
  format: yaml
  label: Bannx Templates API
  slug: bannx-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-templates-api-openapi.yml
- filename: bannx-verified-documents-api-openapi.yml
  format: yaml
  label: Bannx Verified documents API
  slug: bannx-verified-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-verified-documents-api-openapi.yml
- filename: bannx-workflows-api-openapi.yml
  format: yaml
  label: Bannx Workflows API
  slug: bannx-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-workflows-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: bannx.com
  spf: true
hosts:
- cert_expires: Jan 23 04:18:06 2027 GMT
  host: bannx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bannx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bannx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bannx
provider_slug: bannx
slug: bannx-domain-security
source_filename: bannx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bannx.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:18:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bannx.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bannx/security/bannx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Creative Automation
- Design
- Rendering API
- Marketing Tools
- AI Integration
---

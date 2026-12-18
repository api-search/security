---
api_specs:
- filename: expandai-extract-api-openapi.yml
  format: yaml
  label: Expand Extract API
  slug: expandai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-extract-api-openapi.yml
- filename: expandai-fetch-api-openapi.yml
  format: yaml
  label: Expand Fetch API
  slug: expandai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-fetch-api-openapi.yml
- filename: expandai-search-api-openapi.yml
  format: yaml
  label: Expand Search API
  slug: expandai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-search-api-openapi.yml
- filename: expandai-snapshots-api-openapi.yml
  format: yaml
  label: Expand Snapshots API
  slug: expandai-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-snapshots-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: expand.ai
  spf: true
hosts:
- cert_expires: Mar 11 19:59:13 2027 GMT
  host: expand.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Expand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Expand, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Expand
provider_slug: expandai
slug: expandai-domain-security
source_filename: expandai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: expand.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:59:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: expand.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/expandai/security/expandai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Web Scraping
- Web Crawling
- Markdown
- Search
- MCP
- Browser Automation
---

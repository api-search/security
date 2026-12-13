---
api_specs:
- filename: ransack-tools-fetch-api-openapi.yml
  format: yaml
  label: Ransack Fetch API
  slug: ransack-tools-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-fetch-api-openapi.yml
- filename: ransack-tools-research-api-openapi.yml
  format: yaml
  label: Ransack Research API
  slug: ransack-tools-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-research-api-openapi.yml
- filename: ransack-tools-search-api-openapi.yml
  format: yaml
  label: Ransack Search API
  slug: ransack-tools-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-search-api-openapi.yml
- filename: ransack-tools-tasks-api-openapi.yml
  format: yaml
  label: Ransack Tasks API
  slug: ransack-tools-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-tasks-api-openapi.yml
- filename: ransack-tools-usage-api-openapi.yml
  format: yaml
  label: Ransack Usage API
  slug: ransack-tools-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: ransack.tools
  spf: true
hosts:
- cert_expires: Dec 26 06:49:24 2026 GMT
  host: ransack.tools
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ransack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ransack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ransack
provider_slug: ransack-tools
slug: ransack-tools-domain-security
source_filename: ransack-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ransack.tools\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 06:49:24 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ransack.tools\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ransack-tools/security/ransack-tools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Search
- Fetch
- Agent Tools
- Software-as-a-Service
---

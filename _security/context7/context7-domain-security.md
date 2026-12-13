---
api_specs:
- filename: context7-add-api-openapi.yml
  format: yaml
  label: Context7 Add API
  slug: context7-add-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-add-api-openapi.yml
- filename: context7-context-api-openapi.yml
  format: yaml
  label: Context7 Context API
  slug: context7-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-context-api-openapi.yml
- filename: context7-libs-api-openapi.yml
  format: yaml
  label: Context7 Libs API
  slug: context7-libs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-libs-api-openapi.yml
- filename: context7-policies-api-openapi.yml
  format: yaml
  label: Context7 Policies API
  slug: context7-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-policies-api-openapi.yml
- filename: context7-refresh-api-openapi.yml
  format: yaml
  label: Context7 Refresh API
  slug: context7-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-refresh-api-openapi.yml
- filename: context7-add-library-api-openapi.yml
  format: yaml
  label: Context7 Add Library API
  slug: context7-add-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-add-library-api-openapi.yml
- filename: context7-ask-api-openapi.yml
  format: yaml
  label: Context7 Ask API
  slug: context7-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-ask-api-openapi.yml
- filename: context7-metrics-api-openapi.yml
  format: yaml
  label: Context7 Metrics API
  slug: context7-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-metrics-api-openapi.yml
- filename: context7-search-api-openapi.yml
  format: yaml
  label: Context7 Search API
  slug: context7-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-search-api-openapi.yml
- filename: context7-usage-api-openapi.yml
  format: yaml
  label: Context7 Usage API
  slug: context7-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: context7.com
  spf: true
hosts:
- cert_expires: Aug 26 06:50:31 2026 GMT
  host: context7.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Nov 19 23:59:59 2026 GMT
  host: mcp.context7.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Context7 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Context7, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Context7
provider_slug: context7
slug: context7-domain-security
source_filename: context7-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: context7.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Aug 26 06:50:31 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.context7.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Nov 19 23:59:59 2026 GMT\n  hsts: null\ndomains:\n- domain: context7.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/context7/security/context7-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Context
- Documentation
- LLM
- MCP
---

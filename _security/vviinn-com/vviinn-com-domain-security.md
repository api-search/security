---
api_specs:
- filename: vviinn-com-alpha-api-openapi.yml
  format: yaml
  label: vviinn Alpha API
  slug: vviinn-com-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-alpha-api-openapi.yml
- filename: vviinn-com-mcp-api-openapi.yml
  format: yaml
  label: vviinn MCP API
  slug: vviinn-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-mcp-api-openapi.yml
- filename: vviinn-com-product-management-api-openapi.yml
  format: yaml
  label: vviinn Product Management API
  slug: vviinn-com-product-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-product-management-api-openapi.yml
- filename: vviinn-com-services-api-openapi.yml
  format: yaml
  label: vviinn Services API
  slug: vviinn-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-services-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vviinn.com
  spf: true
hosts:
- cert_expires: Feb  1 18:43:26 2027 GMT
  host: vviinn.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: vviinn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vviinn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: vviinn
provider_slug: vviinn-com
slug: vviinn-com-domain-security
source_filename: vviinn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vviinn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:43:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: vviinn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vviinn-com/security/vviinn-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- Search
- Discovery
- Artificial Intelligence
- Product Data
- Semantic
- Visual Search
---

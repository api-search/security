---
api_specs:
- filename: alpinedataworks-com-account-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Account API
  slug: alpinedataworks-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-account-api-openapi.yml
- filename: alpinedataworks-com-billing-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Billing API
  slug: alpinedataworks-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-billing-api-openapi.yml
- filename: alpinedataworks-com-catalog-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Catalog API
  slug: alpinedataworks-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-catalog-api-openapi.yml
- filename: alpinedataworks-com-mcp-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI MCP API
  slug: alpinedataworks-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-mcp-api-openapi.yml
- filename: alpinedataworks-com-products-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Products API
  slug: alpinedataworks-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-products-api-openapi.yml
- filename: alpinedataworks-com-public-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Public API
  slug: alpinedataworks-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alpinedataworks.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 15:15:40 2027 GMT
  host: alpinedataworks.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 00:15:42 2027 GMT
  host: api.alpinedataworks.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AlpineDataWorks.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AlpineDataWorks.AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AlpineDataWorks.AI
provider_slug: alpinedataworks-com
slug: alpinedataworks-com-domain-security
source_filename: alpinedataworks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alpinedataworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:15:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.alpinedataworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:15:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: alpinedataworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alpinedataworks-com/security/alpinedataworks-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Artificial Intelligence
- Intelligence
- Analytics
- Open Data
---

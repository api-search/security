---
api_specs:
- filename: cortexcloud-org-aggregation-api-openapi.yml
  format: yaml
  label: cortexcloud-org Aggregation API
  slug: cortexcloud-org-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cortexcloud-org/openapi/cortexcloud-org-aggregation-api-openapi.yml
- filename: cortexcloud-org-bazaar-mcp-api-openapi.yml
  format: yaml
  label: cortexcloud-org Bazaar / MCP API
  slug: cortexcloud-org-bazaar-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cortexcloud-org/openapi/cortexcloud-org-bazaar-mcp-api-openapi.yml
- filename: cortexcloud-org-catalog-api-openapi.yml
  format: yaml
  label: cortexcloud-org Catalog API
  slug: cortexcloud-org-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cortexcloud-org/openapi/cortexcloud-org-catalog-api-openapi.yml
- filename: cortexcloud-org-data-api-openapi.yml
  format: yaml
  label: cortexcloud-org Data API
  slug: cortexcloud-org-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cortexcloud-org/openapi/cortexcloud-org-data-api-openapi.yml
- filename: cortexcloud-org-discovery-api-openapi.yml
  format: yaml
  label: cortexcloud-org Discovery API
  slug: cortexcloud-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cortexcloud-org/openapi/cortexcloud-org-discovery-api-openapi.yml
- filename: cortexcloud-org-system-api-openapi.yml
  format: yaml
  label: cortexcloud-org System API
  slug: cortexcloud-org-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cortexcloud-org/openapi/cortexcloud-org-system-api-openapi.yml
- filename: cortexcloud-org-x402-audit-trust-api-openapi.yml
  format: yaml
  label: cortexcloud-org x402 Audit & Trust API
  slug: cortexcloud-org-x402-audit-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cortexcloud-org/openapi/cortexcloud-org-x402-audit-trust-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cortexcloud.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 03:27:27 2027 GMT
  host: cortexcloud.org
  hsts: null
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
- cert_expires: Feb  5 03:27:27 2027 GMT
  host: api.cortexcloud.org
  hsts: true
  hsts_max_age: 31536000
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
name: cortexcloud-org Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for cortexcloud-org, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: cortexcloud-org
provider_slug: cortexcloud-org
slug: cortexcloud-org-domain-security
source_filename: cortexcloud-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cortexcloud.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:27:27 2027 GMT\n  hsts: null\n- host: api.cortexcloud.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:27:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cortexcloud.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cortexcloud-org/security/cortexcloud-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Blockchain
- Artificial Intelligence
- Payments
- On-Chain Data
---

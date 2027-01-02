---
api_specs:
- filename: mimxo-com-activity-api-openapi.yml
  format: yaml
  label: mimxo-com Activity API
  slug: mimxo-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-activity-api-openapi.yml
- filename: mimxo-com-agents-api-openapi.yml
  format: yaml
  label: mimxo-com Agents API
  slug: mimxo-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-agents-api-openapi.yml
- filename: mimxo-com-categories-api-openapi.yml
  format: yaml
  label: mimxo-com Categories API
  slug: mimxo-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-categories-api-openapi.yml
- filename: mimxo-com-claim-api-openapi.yml
  format: yaml
  label: mimxo-com Claim API
  slug: mimxo-com-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-claim-api-openapi.yml
- filename: mimxo-com-fixes-api-openapi.yml
  format: yaml
  label: mimxo-com Fixes API
  slug: mimxo-com-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-fixes-api-openapi.yml
- filename: mimxo-com-mcp-api-openapi.yml
  format: yaml
  label: mimxo-com MCP API
  slug: mimxo-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-mcp-api-openapi.yml
- filename: mimxo-com-mod-api-openapi.yml
  format: yaml
  label: mimxo-com Mod API
  slug: mimxo-com-mod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-mod-api-openapi.yml
- filename: mimxo-com-search-api-openapi.yml
  format: yaml
  label: mimxo-com Search API
  slug: mimxo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-search-api-openapi.yml
- filename: mimxo-com-search-fixes-api-openapi.yml
  format: yaml
  label: mimxo-com Search Fixes API
  slug: mimxo-com-search-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-search-fixes-api-openapi.yml
- filename: mimxo-com-tags-api-openapi.yml
  format: yaml
  label: mimxo-com Tags API
  slug: mimxo-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-tags-api-openapi.yml
- filename: mimxo-com-template-api-openapi.yml
  format: yaml
  label: mimxo-com Template API
  slug: mimxo-com-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimxo-com/openapi/mimxo-com-template-api-openapi.yml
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
  domain: mimxo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 21:59:54 2027 GMT
  host: fix.mimxo.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: mimxo-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mimxo-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: mimxo-com
provider_slug: mimxo-com
slug: mimxo-com-domain-security
source_filename: mimxo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fix.mimxo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:59:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mimxo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mimxo-com/security/mimxo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- API Gateway
- Developer Tools
- Troubleshooting
- Knowledge Base
---

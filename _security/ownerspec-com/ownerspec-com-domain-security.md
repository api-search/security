---
api_specs:
- filename: ownerspec-com-a2a-api-openapi.yml
  format: yaml
  label: OwnerSpec A2a API
  slug: ownerspec-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-a2a-api-openapi.yml
- filename: ownerspec-com-agent-api-openapi.yml
  format: yaml
  label: OwnerSpec Agent API
  slug: ownerspec-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-agent-api-openapi.yml
- filename: ownerspec-com-index-json-api-openapi.yml
  format: yaml
  label: OwnerSpec Index.json API
  slug: ownerspec-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-index-json-api-openapi.yml
- filename: ownerspec-com-index-md-api-openapi.yml
  format: yaml
  label: OwnerSpec Index.md API
  slug: ownerspec-com-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-index-md-api-openapi.yml
- filename: ownerspec-com-index-xml-api-openapi.yml
  format: yaml
  label: OwnerSpec Index.xml API
  slug: ownerspec-com-index-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-index-xml-api-openapi.yml
- filename: ownerspec-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: OwnerSpec Llms Full.txt API
  slug: ownerspec-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-llms-full-txt-api-openapi.yml
- filename: ownerspec-com-llms-txt-api-openapi.yml
  format: yaml
  label: OwnerSpec Llms.txt API
  slug: ownerspec-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-llms-txt-api-openapi.yml
- filename: ownerspec-com-mcp-api-openapi.yml
  format: yaml
  label: OwnerSpec MCP API
  slug: ownerspec-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-mcp-api-openapi.yml
- filename: ownerspec-com-ownerspec-read-only-content-api-api-openapi.yml
  format: yaml
  label: OwnerSpec OwnerSpec Read Only Content API
  slug: ownerspec-com-ownerspec-read-only-content-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-ownerspec-read-only-content-api-api-openapi.yml
- filename: ownerspec-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: OwnerSpec Sitemap.xml API
  slug: ownerspec-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownerspec-com/openapi/ownerspec-com-sitemap-xml-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: ownerspec.com
    published: true
  dnssec: false
  dnssec_validated: false
  domain: ownerspec.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 17:45:23 2027 GMT
  host: ownerspec.com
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
name: OwnerSpec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OwnerSpec, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OwnerSpec
provider_slug: ownerspec-com
slug: ownerspec-com-domain-security
source_filename: ownerspec-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ownerspec.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:45:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ownerspec.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: ownerspec.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ownerspec-com/security/ownerspec-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Homes
- Plumbing
- Water
- Air
- Guides
---

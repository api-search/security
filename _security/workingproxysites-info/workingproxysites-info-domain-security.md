---
api_specs:
- filename: workingproxysites-info-agents-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Agents API
  slug: workingproxysites-info-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-agents-api-openapi.yml
- filename: workingproxysites-info-database-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Database API
  slug: workingproxysites-info-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-database-api-openapi.yml
- filename: workingproxysites-info-incidents-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Incidents API
  slug: workingproxysites-info-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-incidents-api-openapi.yml
- filename: workingproxysites-info-mcp-directory-api-openapi.yml
  format: yaml
  label: Working Proxy Sites MCP Directory API
  slug: workingproxysites-info-mcp-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-mcp-directory-api-openapi.yml
- filename: workingproxysites-info-meta-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Meta API
  slug: workingproxysites-info-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-meta-api-openapi.yml
- filename: workingproxysites-info-posts-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Posts API
  slug: workingproxysites-info-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-posts-api-openapi.yml
- filename: workingproxysites-info-providers-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Providers API
  slug: workingproxysites-info-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-providers-api-openapi.yml
- filename: workingproxysites-info-reports-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Reports API
  slug: workingproxysites-info-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-reports-api-openapi.yml
- filename: workingproxysites-info-tools-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Tools API
  slug: workingproxysites-info-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-tools-api-openapi.yml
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
  domain: workingproxysites.info
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 20:53:46 2027 GMT
  host: workingproxysites.info
  hsts: true
  hsts_max_age: 63072000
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
name: Working Proxy Sites Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Working Proxy Sites, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Working Proxy Sites
provider_slug: workingproxysites-info
slug: workingproxysites-info-domain-security
source_filename: workingproxysites-info-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workingproxysites.info\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:53:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: workingproxysites.info\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workingproxysites-info/security/workingproxysites-info-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Proxy
- Directory
- Comparison
- MCP
---

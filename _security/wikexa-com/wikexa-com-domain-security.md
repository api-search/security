---
api_specs:
- filename: wikexa-com-article-api-openapi.yml
  format: yaml
  label: Wikexa Article API
  slug: wikexa-com-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-article-api-openapi.yml
- filename: wikexa-com-define-api-openapi.yml
  format: yaml
  label: Wikexa Define API
  slug: wikexa-com-define-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-define-api-openapi.yml
- filename: wikexa-com-lookup-api-openapi.yml
  format: yaml
  label: Wikexa Lookup API
  slug: wikexa-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-lookup-api-openapi.yml
- filename: wikexa-com-mcp-api-openapi.yml
  format: yaml
  label: Wikexa MCP API
  slug: wikexa-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-mcp-api-openapi.yml
- filename: wikexa-com-papers-api-openapi.yml
  format: yaml
  label: Wikexa Papers API
  slug: wikexa-com-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-papers-api-openapi.yml
- filename: wikexa-com-recent-api-openapi.yml
  format: yaml
  label: Wikexa Recent API
  slug: wikexa-com-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-recent-api-openapi.yml
- filename: wikexa-com-search-api-openapi.yml
  format: yaml
  label: Wikexa Search API
  slug: wikexa-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-search-api-openapi.yml
- filename: wikexa-com-stats-api-openapi.yml
  format: yaml
  label: Wikexa Stats API
  slug: wikexa-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-stats-api-openapi.yml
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
  domain: wikexa.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 03:05:26 2027 GMT
  host: wikexa.com
  hsts: false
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
name: Wikexa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wikexa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Wikexa
provider_slug: wikexa-com
slug: wikexa-com-domain-security
source_filename: wikexa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wikexa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:05:26 2027 GMT\n  hsts: false\ndomains:\n- domain: wikexa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wikexa-com/security/wikexa-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Knowledge API
- AI Agents
- Structured Data
- Free Tier
- Open Data
---

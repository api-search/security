---
api_specs:
- filename: waj-ai-a2a-api-openapi.yml
  format: yaml
  label: WAJ A2a API
  slug: waj-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-a2a-api-openapi.yml
- filename: waj-ai-blog-api-openapi.yml
  format: yaml
  label: WAJ Blog API
  slug: waj-ai-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-api-openapi.yml
- filename: waj-ai-blog-markdown-api-openapi.yml
  format: yaml
  label: WAJ Blog Markdown API
  slug: waj-ai-blog-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-markdown-api-openapi.yml
- filename: waj-ai-blog-search-api-openapi.yml
  format: yaml
  label: WAJ Blog Search API
  slug: waj-ai-blog-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-search-api-openapi.yml
- filename: waj-ai-docs-markdown-api-openapi.yml
  format: yaml
  label: WAJ Docs Markdown API
  slug: waj-ai-docs-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-markdown-api-openapi.yml
- filename: waj-ai-docs-search-api-openapi.yml
  format: yaml
  label: WAJ Docs Search API
  slug: waj-ai-docs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-search-api-openapi.yml
- filename: waj-ai-docs-sidebar-api-openapi.yml
  format: yaml
  label: WAJ Docs Sidebar API
  slug: waj-ai-docs-sidebar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-sidebar-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: waj.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 14 21:18:18 2027 GMT
  host: waj.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WAJ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WAJ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WAJ
provider_slug: waj-ai
slug: waj-ai-domain-security
source_filename: waj-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waj.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:18:18 2027 GMT\n  hsts: false\ndomains:\n- domain: waj.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waj-ai/security/waj-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Salon
- Booking
- Point-of-Sale
- Business Management
- MCP
- A2A
- Healthcare
- Middle East
---

---
api_specs:
- filename: influence-so-discovery-api-openapi.yml
  format: yaml
  label: Influence Discovery API
  slug: influence-so-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-discovery-api-openapi.yml
- filename: influence-so-markdown-api-openapi.yml
  format: yaml
  label: Influence Markdown API
  slug: influence-so-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-markdown-api-openapi.yml
- filename: influence-so-mcp-api-openapi.yml
  format: yaml
  label: Influence MCP API
  slug: influence-so-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-mcp-api-openapi.yml
- filename: influence-so-media-api-openapi.yml
  format: yaml
  label: Influence Media API
  slug: influence-so-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-media-api-openapi.yml
- filename: influence-so-navigation-api-openapi.yml
  format: yaml
  label: Influence Navigation API
  slug: influence-so-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-navigation-api-openapi.yml
- filename: influence-so-pages-api-openapi.yml
  format: yaml
  label: Influence Pages API
  slug: influence-so-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-pages-api-openapi.yml
- filename: influence-so-search-api-openapi.yml
  format: yaml
  label: Influence Search API
  slug: influence-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-search-api-openapi.yml
- filename: influence-so-tools-api-openapi.yml
  format: yaml
  label: Influence Tools API
  slug: influence-so-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-tools-api-openapi.yml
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
  domain: influence.so
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 01:46:59 2027 GMT
  host: influence.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 20:40:57 2027 GMT
  host: docs.influence.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Influence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Influence, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Influence
provider_slug: influence-so
slug: influence-so-domain-security
source_filename: influence-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: influence.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 01:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.influence.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 20:40:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: influence.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/influence-so/security/influence-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Artificial Intelligence
- Scheduling
- Marketing
- Automation
- Company
---

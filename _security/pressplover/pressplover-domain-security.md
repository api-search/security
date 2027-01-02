---
api_specs:
- filename: pressplover-accounts-api-openapi.yml
  format: yaml
  label: Pressplover Accounts API
  slug: pressplover-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-accounts-api-openapi.yml
- filename: pressplover-discovery-api-openapi.yml
  format: yaml
  label: Pressplover Discovery API
  slug: pressplover-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-discovery-api-openapi.yml
- filename: pressplover-oauth-api-openapi.yml
  format: yaml
  label: Pressplover OAuth API
  slug: pressplover-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-oauth-api-openapi.yml
- filename: pressplover-posts-api-openapi.yml
  format: yaml
  label: Pressplover Posts API
  slug: pressplover-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-posts-api-openapi.yml
- filename: pressplover-webhooks-api-openapi.yml
  format: yaml
  label: Pressplover Webhooks API
  slug: pressplover-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pressplover.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jul  3 21:17:26 2027 GMT
  host: pressplover.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pressplover Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pressplover, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pressplover
provider_slug: pressplover
slug: pressplover-domain-security
source_filename: pressplover-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pressplover.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 21:17:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pressplover.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pressplover/security/pressplover-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Press Releases
- News
- AI Agents
- MCP
- Content Moderation
- User Generated Content
---

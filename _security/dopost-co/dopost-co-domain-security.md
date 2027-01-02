---
api_specs:
- filename: dopost-co-social-accounts-api-openapi.yml
  format: yaml
  label: dopost Social Accounts API
  slug: dopost-co-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-social-accounts-api-openapi.yml
- filename: dopost-co-analytics-api-openapi.yml
  format: yaml
  label: dopost Analytics API
  slug: dopost-co-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-analytics-api-openapi.yml
- filename: dopost-co-automations-api-openapi.yml
  format: yaml
  label: dopost Automations API
  slug: dopost-co-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-automations-api-openapi.yml
- filename: dopost-co-bio-page-api-openapi.yml
  format: yaml
  label: dopost Bio page API
  slug: dopost-co-bio-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-bio-page-api-openapi.yml
- filename: dopost-co-media-api-openapi.yml
  format: yaml
  label: dopost Media API
  slug: dopost-co-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-media-api-openapi.yml
- filename: dopost-co-posts-api-openapi.yml
  format: yaml
  label: dopost Posts API
  slug: dopost-co-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-posts-api-openapi.yml
- filename: dopost-co-public-downloads-api-openapi.yml
  format: yaml
  label: dopost Public downloads API
  slug: dopost-co-public-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-public-downloads-api-openapi.yml
- filename: dopost-co-recurring-posts-api-openapi.yml
  format: yaml
  label: dopost Recurring posts API
  slug: dopost-co-recurring-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-recurring-posts-api-openapi.yml
- filename: dopost-co-workspaces-api-openapi.yml
  format: yaml
  label: dopost Workspaces API
  slug: dopost-co-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-workspaces-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dopost.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 09:30:08 2027 GMT
  host: dopost.co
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
name: dopost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dopost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: dopost
provider_slug: dopost-co
slug: dopost-co-domain-security
source_filename: dopost-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dopost.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:30:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dopost.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dopost-co/security/dopost-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Scheduling
- Publishing
- Instagram
- Facebook
- TikTok
- Pinterest
- X / Twitter
- YouTube
- Content Management
- REST
---

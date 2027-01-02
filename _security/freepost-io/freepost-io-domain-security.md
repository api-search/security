---
api_specs:
- filename: freepost-io-accounts-api-openapi.yml
  format: yaml
  label: Freepost Accounts API
  slug: freepost-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-accounts-api-openapi.yml
- filename: freepost-io-analytics-api-openapi.yml
  format: yaml
  label: Freepost Analytics API
  slug: freepost-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-analytics-api-openapi.yml
- filename: freepost-io-comments-api-openapi.yml
  format: yaml
  label: Freepost Comments API
  slug: freepost-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-comments-api-openapi.yml
- filename: freepost-io-media-api-openapi.yml
  format: yaml
  label: Freepost Media API
  slug: freepost-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-media-api-openapi.yml
- filename: freepost-io-platforms-api-openapi.yml
  format: yaml
  label: Freepost Platforms API
  slug: freepost-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-platforms-api-openapi.yml
- filename: freepost-io-posts-api-openapi.yml
  format: yaml
  label: Freepost Posts API
  slug: freepost-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-posts-api-openapi.yml
- filename: freepost-io-profile-updates-api-openapi.yml
  format: yaml
  label: Freepost Profile Updates API
  slug: freepost-io-profile-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-profile-updates-api-openapi.yml
- filename: freepost-io-publications-api-openapi.yml
  format: yaml
  label: Freepost Publications API
  slug: freepost-io-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-publications-api-openapi.yml
- filename: freepost-io-schedules-api-openapi.yml
  format: yaml
  label: Freepost Schedules API
  slug: freepost-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-schedules-api-openapi.yml
- filename: freepost-io-usage-api-openapi.yml
  format: yaml
  label: Freepost Usage API
  slug: freepost-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-usage-api-openapi.yml
- filename: freepost-io-webhooks-api-openapi.yml
  format: yaml
  label: Freepost Webhooks API
  slug: freepost-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freepost.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 03:27:48 2027 GMT
  host: freepost.io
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
name: Freepost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freepost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Freepost
provider_slug: freepost-io
slug: freepost-io-domain-security
source_filename: freepost-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freepost.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 03:27:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: freepost.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freepost-io/security/freepost-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Social Media Management
- Publishing
- Scheduling
- MCP
- AI Agents
- Webhook
- Analytics
- China
---

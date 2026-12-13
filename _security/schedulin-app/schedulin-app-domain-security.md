---
api_specs:
- filename: schedulin-app-analytics-api-openapi.yml
  format: yaml
  label: Schedulin Analytics API
  slug: schedulin-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-analytics-api-openapi.yml
- filename: schedulin-app-client-profiles-api-openapi.yml
  format: yaml
  label: Schedulin Client Profiles API
  slug: schedulin-app-client-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-client-profiles-api-openapi.yml
- filename: schedulin-app-ideas-api-openapi.yml
  format: yaml
  label: Schedulin Ideas API
  slug: schedulin-app-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-ideas-api-openapi.yml
- filename: schedulin-app-media-api-openapi.yml
  format: yaml
  label: Schedulin Media API
  slug: schedulin-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-media-api-openapi.yml
- filename: schedulin-app-platforms-api-openapi.yml
  format: yaml
  label: Schedulin Platforms API
  slug: schedulin-app-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-platforms-api-openapi.yml
- filename: schedulin-app-posts-api-openapi.yml
  format: yaml
  label: Schedulin Posts API
  slug: schedulin-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-posts-api-openapi.yml
- filename: schedulin-app-social-accounts-api-openapi.yml
  format: yaml
  label: Schedulin Social Accounts API
  slug: schedulin-app-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-social-accounts-api-openapi.yml
- filename: schedulin-app-studio-api-openapi.yml
  format: yaml
  label: Schedulin Studio API
  slug: schedulin-app-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-studio-api-openapi.yml
- filename: schedulin-app-tags-api-openapi.yml
  format: yaml
  label: Schedulin Tags API
  slug: schedulin-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-tags-api-openapi.yml
- filename: schedulin-app-webhooks-api-openapi.yml
  format: yaml
  label: Schedulin Webhooks API
  slug: schedulin-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-webhooks-api-openapi.yml
- filename: schedulin-app-workspace-api-openapi.yml
  format: yaml
  label: Schedulin Workspace API
  slug: schedulin-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-workspace-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: schedulin.app
  spf: true
hosts:
- cert_expires: Feb  5 15:38:53 2027 GMT
  host: schedulin.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Schedulin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schedulin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Schedulin
provider_slug: schedulin-app
slug: schedulin-app-domain-security
source_filename: schedulin-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schedulin.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:38:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: schedulin.app\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schedulin-app/security/schedulin-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media Scheduling
- AI Assistant
- REST API
- Analytics
---

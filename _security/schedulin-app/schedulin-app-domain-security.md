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
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: schedulin.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb  5 15:38:53 2027 GMT
  host: schedulin.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:19:33 2027 GMT
  host: developers.schedulin.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 17:30:54 2027 GMT
  host: api.schedulin.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Schedulin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schedulin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Schedulin
provider_slug: schedulin-app
slug: schedulin-app-domain-security
source_filename: schedulin-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schedulin.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:38:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.schedulin.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:19:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.schedulin.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:30:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: schedulin.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schedulin-app/security/schedulin-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media Scheduling
- AI Assistant
- REST API
- Analytics
---

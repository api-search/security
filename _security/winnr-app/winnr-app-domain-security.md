---
api_specs:
- filename: winnr-app-account-api-openapi.yml
  format: yaml
  label: Winnr Account API
  slug: winnr-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-account-api-openapi.yml
- filename: winnr-app-brand-api-openapi.yml
  format: yaml
  label: Winnr Brand API
  slug: winnr-app-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-brand-api-openapi.yml
- filename: winnr-app-domains-api-openapi.yml
  format: yaml
  label: Winnr Domains API
  slug: winnr-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-domains-api-openapi.yml
- filename: winnr-app-email-user-templates-api-openapi.yml
  format: yaml
  label: Winnr Email User Templates API
  slug: winnr-app-email-user-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-email-user-templates-api-openapi.yml
- filename: winnr-app-email-users-api-openapi.yml
  format: yaml
  label: Winnr Email Users API
  slug: winnr-app-email-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-email-users-api-openapi.yml
- filename: winnr-app-export-api-openapi.yml
  format: yaml
  label: Winnr Export API
  slug: winnr-app-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-export-api-openapi.yml
- filename: winnr-app-inbox-api-openapi.yml
  format: yaml
  label: Winnr Inbox API
  slug: winnr-app-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-inbox-api-openapi.yml
- filename: winnr-app-jobs-api-openapi.yml
  format: yaml
  label: Winnr Jobs API
  slug: winnr-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-jobs-api-openapi.yml
- filename: winnr-app-messages-api-openapi.yml
  format: yaml
  label: Winnr Messages API
  slug: winnr-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-messages-api-openapi.yml
- filename: winnr-app-onboarding-api-openapi.yml
  format: yaml
  label: Winnr Onboarding API
  slug: winnr-app-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-onboarding-api-openapi.yml
- filename: winnr-app-pre-warmed-marketplace-api-openapi.yml
  format: yaml
  label: Winnr Pre-warmed Marketplace API
  slug: winnr-app-pre-warmed-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-pre-warmed-marketplace-api-openapi.yml
- filename: winnr-app-reseller-api-openapi.yml
  format: yaml
  label: Winnr Reseller API
  slug: winnr-app-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-reseller-api-openapi.yml
- filename: winnr-app-team-users-api-openapi.yml
  format: yaml
  label: Winnr Team Users API
  slug: winnr-app-team-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-team-users-api-openapi.yml
- filename: winnr-app-tokens-api-openapi.yml
  format: yaml
  label: Winnr Tokens API
  slug: winnr-app-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-tokens-api-openapi.yml
- filename: winnr-app-uploads-api-openapi.yml
  format: yaml
  label: Winnr Uploads API
  slug: winnr-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-uploads-api-openapi.yml
- filename: winnr-app-warming-api-openapi.yml
  format: yaml
  label: Winnr Warming API
  slug: winnr-app-warming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-warming-api-openapi.yml
- filename: winnr-app-webhooks-api-openapi.yml
  format: yaml
  label: Winnr Webhooks API
  slug: winnr-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: winnr.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: winnr.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 17:35:52 2027 GMT
  host: app.winnr.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.winnr.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Winnr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Winnr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Winnr
provider_slug: winnr-app
slug: winnr-app-domain-security
source_filename: winnr-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: winnr.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.winnr.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 17:35:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.winnr.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: winnr.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/winnr-app/security/winnr-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cold Email
- SMTP
- Software-as-a-Service
- Marketing
---

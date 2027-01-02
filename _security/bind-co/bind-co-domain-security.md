---
api_specs:
- filename: bind-co-contacts-api-openapi.yml
  format: yaml
  label: bind.co Contacts API
  slug: bind-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-contacts-api-openapi.yml
- filename: bind-co-drafts-api-openapi.yml
  format: yaml
  label: bind.co Drafts API
  slug: bind-co-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-drafts-api-openapi.yml
- filename: bind-co-emails-api-openapi.yml
  format: yaml
  label: bind.co Emails API
  slug: bind-co-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-emails-api-openapi.yml
- filename: bind-co-oauth2-api-openapi.yml
  format: yaml
  label: bind.co O Auth2 API
  slug: bind-co-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-api-openapi.yml
- filename: bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
  format: yaml
  label: bind.co OAuth2 Client Webhook Management (Developer) API
  slug: bind-co-oauth2-client-webhook-management-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
- filename: bind-co-operations-catalogue-api-openapi.yml
  format: yaml
  label: bind.co Operations Catalogue API
  slug: bind-co-operations-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-catalogue-api-openapi.yml
- filename: bind-co-operations-cra-eligible-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:cra Eligible Expenses API
  slug: bind-co-operations-cra-eligible-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-cra-eligible-expenses-api-openapi.yml
- filename: bind-co-operations-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:expenses API
  slug: bind-co-operations-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-expenses-api-openapi.yml
- filename: bind-co-operations-payroll-operations-api-openapi.yml
  format: yaml
  label: bind.co Operations:payroll Operations API
  slug: bind-co-operations-payroll-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-payroll-operations-api-openapi.yml
- filename: bind-co-operations-to-dos-api-openapi.yml
  format: yaml
  label: bind.co Operations:to Dos API
  slug: bind-co-operations-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-to-dos-api-openapi.yml
- filename: bind-co-profile-api-openapi.yml
  format: yaml
  label: bind.co Profile API
  slug: bind-co-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-profile-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bind.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 07:19:18 2027 GMT
  host: bind.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: bind.co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for bind.co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: bind.co
provider_slug: bind-co
slug: bind-co-domain-security
source_filename: bind-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bind.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:19:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bind.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bind-co/security/bind-co-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Email
- Inbox
- Gmail
- Outlook
- Contacts
- Consent
- OAuth
- Webhook
- AI Agents
---

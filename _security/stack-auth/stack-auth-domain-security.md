---
api_specs:
- filename: stack-auth-auth-api-openapi.yml
  format: yaml
  label: Stack Auth API
  slug: stack-auth-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-auth-api-openapi.yml
- filename: stack-auth-connected-accounts-api-openapi.yml
  format: yaml
  label: Stack Auth Connected Accounts API
  slug: stack-auth-connected-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-connected-accounts-api-openapi.yml
- filename: stack-auth-contact-channels-api-openapi.yml
  format: yaml
  label: Stack Auth Contact Channels API
  slug: stack-auth-contact-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-contact-channels-api-openapi.yml
- filename: stack-auth-emails-api-openapi.yml
  format: yaml
  label: Stack Auth Emails API
  slug: stack-auth-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-emails-api-openapi.yml
- filename: stack-auth-sessions-api-openapi.yml
  format: yaml
  label: Stack Auth Sessions API
  slug: stack-auth-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-sessions-api-openapi.yml
- filename: stack-auth-stack-auth-rest-api-api-openapi.yml
  format: yaml
  label: Stack Auth Stack Auth REST API
  slug: stack-auth-stack-auth-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-stack-auth-rest-api-api-openapi.yml
- filename: stack-auth-team-api-keys-api-openapi.yml
  format: yaml
  label: Stack Auth Team Api Keys API
  slug: stack-auth-team-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-team-api-keys-api-openapi.yml
- filename: stack-auth-team-memberships-api-openapi.yml
  format: yaml
  label: Stack Auth Team Memberships API
  slug: stack-auth-team-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-team-memberships-api-openapi.yml
- filename: stack-auth-team-permissions-api-openapi.yml
  format: yaml
  label: Stack Auth Team Permissions API
  slug: stack-auth-team-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-team-permissions-api-openapi.yml
- filename: stack-auth-teams-api-openapi.yml
  format: yaml
  label: Stack Auth Teams API
  slug: stack-auth-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-teams-api-openapi.yml
- filename: stack-auth-user-api-keys-api-openapi.yml
  format: yaml
  label: Stack Auth User Api Keys API
  slug: stack-auth-user-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-user-api-keys-api-openapi.yml
- filename: stack-auth-users-api-openapi.yml
  format: yaml
  label: Stack Auth Users API
  slug: stack-auth-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-users-api-openapi.yml
- filename: stack-auth-webhooks-api-openapi.yml
  format: yaml
  label: Stack Auth Webhooks API
  slug: stack-auth-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-webhooks-api-openapi.yml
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
  domain: stack-auth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 03:45:59 2027 GMT
  host: stack-auth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 21:44:48 2027 GMT
  host: docs.stack-auth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 14:46:13 2027 GMT
  host: api.stack-auth.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stack Auth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stack Auth, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stack Auth
provider_slug: stack-auth
slug: stack-auth-domain-security
source_filename: stack-auth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stack-auth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:45:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.stack-auth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:44:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.stack-auth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:46:13 2027 GMT\n  hsts: false\ndomains:\n- domain: stack-auth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stack-auth/security/stack-auth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- User Management
- Open Source
- Self-Hosted
- Identity
- Organization
- RBAC
- A2A
---

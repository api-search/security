---
api_specs:
- filename: lightfield-accounts-api-openapi.yml
  format: yaml
  label: Lightfield Accounts API
  slug: lightfield-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-accounts-api-openapi.yml
- filename: lightfield-auth-api-openapi.yml
  format: yaml
  label: Lightfield Auth API
  slug: lightfield-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-auth-api-openapi.yml
- filename: lightfield-contacts-api-openapi.yml
  format: yaml
  label: Lightfield Contacts API
  slug: lightfield-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-contacts-api-openapi.yml
- filename: lightfield-emails-api-openapi.yml
  format: yaml
  label: Lightfield Emails API
  slug: lightfield-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-emails-api-openapi.yml
- filename: lightfield-files-api-openapi.yml
  format: yaml
  label: Lightfield Files API
  slug: lightfield-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-files-api-openapi.yml
- filename: lightfield-lists-api-openapi.yml
  format: yaml
  label: Lightfield Lists API
  slug: lightfield-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-lists-api-openapi.yml
- filename: lightfield-meetings-api-openapi.yml
  format: yaml
  label: Lightfield Meetings API
  slug: lightfield-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-meetings-api-openapi.yml
- filename: lightfield-members-api-openapi.yml
  format: yaml
  label: Lightfield Members API
  slug: lightfield-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-members-api-openapi.yml
- filename: lightfield-notes-api-openapi.yml
  format: yaml
  label: Lightfield Notes API
  slug: lightfield-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-notes-api-openapi.yml
- filename: lightfield-objects-api-openapi.yml
  format: yaml
  label: Lightfield Objects API
  slug: lightfield-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-objects-api-openapi.yml
- filename: lightfield-opportunities-api-openapi.yml
  format: yaml
  label: Lightfield Opportunities API
  slug: lightfield-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-opportunities-api-openapi.yml
- filename: lightfield-tasks-api-openapi.yml
  format: yaml
  label: Lightfield Tasks API
  slug: lightfield-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-tasks-api-openapi.yml
- filename: lightfield-workflow-run-api-openapi.yml
  format: yaml
  label: Lightfield Workflow Run API
  slug: lightfield-workflow-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightfield/openapi/lightfield-workflow-run-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lightfield.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - stripe
  - zoom
hosts:
- cert_expires: Feb 26 09:25:23 2027 GMT
  host: lightfield.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 09:25:23 2027 GMT
  host: docs.lightfield.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: api.lightfield.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lightfield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightfield, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lightfield
provider_slug: lightfield
slug: lightfield-domain-security
source_filename: lightfield-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lightfield.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:25:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lightfield.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:25:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lightfield.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lightfield.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  - zoom\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightfield/security/lightfield-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Application
- CRM
- Sales
- Artificial Intelligence
- Agents
- Go-To-Market
- Productivity
- Software-as-a-Service
---

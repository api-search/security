---
api_specs:
- filename: bombbomb-accounts-api-openapi.yml
  format: yaml
  label: BombBomb Accounts API
  slug: bombbomb-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-accounts-api-openapi.yml
- filename: bombbomb-automations-api-openapi.yml
  format: yaml
  label: BombBomb Automations API
  slug: bombbomb-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-automations-api-openapi.yml
- filename: bombbomb-contacts-api-openapi.yml
  format: yaml
  label: BombBomb Contacts API
  slug: bombbomb-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-contacts-api-openapi.yml
- filename: bombbomb-curriculum-api-openapi.yml
  format: yaml
  label: BombBomb Curriculum API
  slug: bombbomb-curriculum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-curriculum-api-openapi.yml
- filename: bombbomb-emails-api-openapi.yml
  format: yaml
  label: BombBomb Emails API
  slug: bombbomb-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-emails-api-openapi.yml
- filename: bombbomb-files-api-openapi.yml
  format: yaml
  label: BombBomb Files API
  slug: bombbomb-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-files-api-openapi.yml
- filename: bombbomb-forms-api-openapi.yml
  format: yaml
  label: BombBomb Forms API
  slug: bombbomb-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-forms-api-openapi.yml
- filename: bombbomb-integrations-api-openapi.yml
  format: yaml
  label: BombBomb Integrations API
  slug: bombbomb-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-integrations-api-openapi.yml
- filename: bombbomb-lists-api-openapi.yml
  format: yaml
  label: BombBomb Lists API
  slug: bombbomb-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-lists-api-openapi.yml
- filename: bombbomb-orders-api-openapi.yml
  format: yaml
  label: BombBomb Orders API
  slug: bombbomb-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-orders-api-openapi.yml
- filename: bombbomb-prompts-api-openapi.yml
  format: yaml
  label: BombBomb Prompts API
  slug: bombbomb-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-prompts-api-openapi.yml
- filename: bombbomb-socials-api-openapi.yml
  format: yaml
  label: BombBomb Socials API
  slug: bombbomb-socials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-socials-api-openapi.yml
- filename: bombbomb-teams-api-openapi.yml
  format: yaml
  label: BombBomb Teams API
  slug: bombbomb-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-teams-api-openapi.yml
- filename: bombbomb-users-api-openapi.yml
  format: yaml
  label: BombBomb Users API
  slug: bombbomb-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-users-api-openapi.yml
- filename: bombbomb-utilities-api-openapi.yml
  format: yaml
  label: BombBomb Utilities API
  slug: bombbomb-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-utilities-api-openapi.yml
- filename: bombbomb-videos-api-openapi.yml
  format: yaml
  label: BombBomb Videos API
  slug: bombbomb-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-videos-api-openapi.yml
- filename: bombbomb-webhooks-api-openapi.yml
  format: yaml
  label: BombBomb Webhooks API
  slug: bombbomb-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-webhooks-api-openapi.yml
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
  domain: bombbomb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - twilio
hosts:
- cert_expires: Jan 25 14:13:13 2027 GMT
  host: bombbomb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 10:30:08 2027 GMT
  host: developer.bombbomb.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 23:33:43 2027 GMT
  host: api.bombbomb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BombBomb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BombBomb, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BombBomb
provider_slug: bombbomb
slug: bombbomb-domain-security
source_filename: bombbomb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bombbomb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:13:13 2027 GMT\n  hsts: false\n- host: developer.bombbomb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:30:08 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.bombbomb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 14 23:33:43 2027 GMT\n  hsts: null\ndomains:\n- domain: bombbomb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bombbomb/security/bombbomb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video Messaging
- Sales
- Marketing
- Human Resources
---

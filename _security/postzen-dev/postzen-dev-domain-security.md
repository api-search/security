---
api_specs:
- filename: postzen-dev-accounts-api-openapi.yml
  format: yaml
  label: postzen-dev Accounts API
  slug: postzen-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-accounts-api-openapi.yml
- filename: postzen-dev-analytics-api-openapi.yml
  format: yaml
  label: postzen-dev Analytics API
  slug: postzen-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-analytics-api-openapi.yml
- filename: postzen-dev-api-keys-api-openapi.yml
  format: yaml
  label: postzen-dev API Keys API
  slug: postzen-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-api-keys-api-openapi.yml
- filename: postzen-dev-comment-automations-api-openapi.yml
  format: yaml
  label: postzen-dev Comment Automations API
  slug: postzen-dev-comment-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-comment-automations-api-openapi.yml
- filename: postzen-dev-connect-api-openapi.yml
  format: yaml
  label: postzen-dev Connect API
  slug: postzen-dev-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-connect-api-openapi.yml
- filename: postzen-dev-contacts-api-openapi.yml
  format: yaml
  label: postzen-dev Contacts API
  slug: postzen-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-contacts-api-openapi.yml
- filename: postzen-dev-inbox-api-openapi.yml
  format: yaml
  label: postzen-dev Inbox API
  slug: postzen-dev-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-inbox-api-openapi.yml
- filename: postzen-dev-media-api-openapi.yml
  format: yaml
  label: postzen-dev Media API
  slug: postzen-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-media-api-openapi.yml
- filename: postzen-dev-posts-api-openapi.yml
  format: yaml
  label: postzen-dev Posts API
  slug: postzen-dev-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-posts-api-openapi.yml
- filename: postzen-dev-profiles-api-openapi.yml
  format: yaml
  label: postzen-dev Profiles API
  slug: postzen-dev-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-profiles-api-openapi.yml
- filename: postzen-dev-queues-api-openapi.yml
  format: yaml
  label: postzen-dev Queues API
  slug: postzen-dev-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-queues-api-openapi.yml
- filename: postzen-dev-webhook-events-api-openapi.yml
  format: yaml
  label: postzen-dev Webhook Events API
  slug: postzen-dev-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-webhook-events-api-openapi.yml
- filename: postzen-dev-webhooks-api-openapi.yml
  format: yaml
  label: postzen-dev Webhooks API
  slug: postzen-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postzen-dev/openapi/postzen-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: postzen.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 17:54:59 2027 GMT
  host: postzen.dev
  hsts: false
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
- cert_expires: Jan 15 07:29:53 2027 GMT
  host: docs.postzen.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 13:06:28 2027 GMT
  host: api.postzen.dev
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: postzen-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for postzen-dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: postzen-dev
provider_slug: postzen-dev
slug: postzen-dev-domain-security
source_filename: postzen-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postzen.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:54:59 2027 GMT\n  hsts: false\n- host: docs.postzen.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 07:29:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.postzen.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:06:28 2027 GMT\n  hsts: null\ndomains:\n- domain: postzen.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postzen-dev/security/postzen-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Developer Tools
- AI Agents
- Automation
---

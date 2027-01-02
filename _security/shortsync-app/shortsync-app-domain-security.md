---
api_specs:
- filename: shortsync-app-analytics-api-openapi.yml
  format: yaml
  label: ShortSync Analytics API
  slug: shortsync-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-analytics-api-openapi.yml
- filename: shortsync-app-billing-api-openapi.yml
  format: yaml
  label: ShortSync Billing API
  slug: shortsync-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-billing-api-openapi.yml
- filename: shortsync-app-comment-dms-api-openapi.yml
  format: yaml
  label: ShortSync Comment DMs API
  slug: shortsync-app-comment-dms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-comment-dms-api-openapi.yml
- filename: shortsync-app-connections-api-openapi.yml
  format: yaml
  label: ShortSync Connections API
  slug: shortsync-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-connections-api-openapi.yml
- filename: shortsync-app-identity-api-openapi.yml
  format: yaml
  label: ShortSync Identity API
  slug: shortsync-app-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-identity-api-openapi.yml
- filename: shortsync-app-imports-api-openapi.yml
  format: yaml
  label: ShortSync Imports API
  slug: shortsync-app-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-imports-api-openapi.yml
- filename: shortsync-app-inbox-api-openapi.yml
  format: yaml
  label: ShortSync Inbox API
  slug: shortsync-app-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-inbox-api-openapi.yml
- filename: shortsync-app-podcast-api-openapi.yml
  format: yaml
  label: ShortSync Podcast API
  slug: shortsync-app-podcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-podcast-api-openapi.yml
- filename: shortsync-app-posts-api-openapi.yml
  format: yaml
  label: ShortSync Posts API
  slug: shortsync-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-posts-api-openapi.yml
- filename: shortsync-app-repurposing-api-openapi.yml
  format: yaml
  label: ShortSync Repurposing API
  slug: shortsync-app-repurposing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-repurposing-api-openapi.yml
- filename: shortsync-app-team-api-openapi.yml
  format: yaml
  label: ShortSync Team API
  slug: shortsync-app-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-team-api-openapi.yml
- filename: shortsync-app-uploads-api-openapi.yml
  format: yaml
  label: ShortSync Uploads API
  slug: shortsync-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-uploads-api-openapi.yml
- filename: shortsync-app-webhooks-api-openapi.yml
  format: yaml
  label: ShortSync Webhooks API
  slug: shortsync-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shortsync.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 08:31:23 2027 GMT
  host: shortsync.app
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
- cert_expires: Jan 27 08:31:23 2027 GMT
  host: www.shortsync.app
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
- cert_expires: Mar  7 08:20:14 2027 GMT
  host: api.shortsync.app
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
name: ShortSync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShortSync, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ShortSync
provider_slug: shortsync-app
slug: shortsync-app-domain-security
source_filename: shortsync-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shortsync.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:31:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.shortsync.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:31:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.shortsync.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:20:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shortsync.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx:\
  \ 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shortsync-app/security/shortsync-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Scheduling
- Automation
- Creators
---

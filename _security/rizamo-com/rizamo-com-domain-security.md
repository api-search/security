---
api_specs:
- filename: rizamo-com-accounts-api-openapi.yml
  format: yaml
  label: Rizamo Accounts API
  slug: rizamo-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-accounts-api-openapi.yml
- filename: rizamo-com-analytics-api-openapi.yml
  format: yaml
  label: Rizamo Analytics API
  slug: rizamo-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-analytics-api-openapi.yml
- filename: rizamo-com-billing-api-openapi.yml
  format: yaml
  label: Rizamo Billing API
  slug: rizamo-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-billing-api-openapi.yml
- filename: rizamo-com-comment-automations-api-openapi.yml
  format: yaml
  label: Rizamo Comment automations API
  slug: rizamo-com-comment-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-comment-automations-api-openapi.yml
- filename: rizamo-com-custom-fields-api-openapi.yml
  format: yaml
  label: Rizamo Custom fields API
  slug: rizamo-com-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-custom-fields-api-openapi.yml
- filename: rizamo-com-events-api-openapi.yml
  format: yaml
  label: Rizamo Events API
  slug: rizamo-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-events-api-openapi.yml
- filename: rizamo-com-inbox-api-openapi.yml
  format: yaml
  label: Rizamo Inbox API
  slug: rizamo-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-inbox-api-openapi.yml
- filename: rizamo-com-links-api-openapi.yml
  format: yaml
  label: Rizamo Links API
  slug: rizamo-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-links-api-openapi.yml
- filename: rizamo-com-media-api-openapi.yml
  format: yaml
  label: Rizamo Media API
  slug: rizamo-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-media-api-openapi.yml
- filename: rizamo-com-network-posts-api-openapi.yml
  format: yaml
  label: Rizamo Network posts API
  slug: rizamo-com-network-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-network-posts-api-openapi.yml
- filename: rizamo-com-posts-api-openapi.yml
  format: yaml
  label: Rizamo Posts API
  slug: rizamo-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-posts-api-openapi.yml
- filename: rizamo-com-profiles-api-openapi.yml
  format: yaml
  label: Rizamo Profiles API
  slug: rizamo-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-profiles-api-openapi.yml
- filename: rizamo-com-team-api-openapi.yml
  format: yaml
  label: Rizamo Team API
  slug: rizamo-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-team-api-openapi.yml
- filename: rizamo-com-webhooks-api-openapi.yml
  format: yaml
  label: Rizamo Webhooks API
  slug: rizamo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-webhooks-api-openapi.yml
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
  domain: rizamo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 10:38:03 2027 GMT
  host: rizamo.com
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
- cert_expires: Jan 21 10:47:23 2027 GMT
  host: docs.rizamo.com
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
- cert_expires: Feb  7 10:36:56 2027 GMT
  host: api.rizamo.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rizamo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rizamo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rizamo
provider_slug: rizamo-com
slug: rizamo-com-domain-security
source_filename: rizamo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rizamo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:38:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.rizamo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:47:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rizamo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:36:56 2027 GMT\n  hsts: null\ndomains:\n- domain: rizamo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rizamo-com/security/rizamo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media API
- AI Agents
- Marketing Automation
- Webhook
- MCP Server
- SDK
- CLI
---

---
api_specs:
- filename: breakreach-com-accounts-api-openapi.yml
  format: yaml
  label: Breakreach Accounts API
  slug: breakreach-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-accounts-api-openapi.yml
- filename: breakreach-com-analytics-api-openapi.yml
  format: yaml
  label: Breakreach Analytics API
  slug: breakreach-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-analytics-api-openapi.yml
- filename: breakreach-com-comment-dm-rules-api-openapi.yml
  format: yaml
  label: Breakreach Comment Dm Rules API
  slug: breakreach-com-comment-dm-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-comment-dm-rules-api-openapi.yml
- filename: breakreach-com-comments-api-openapi.yml
  format: yaml
  label: Breakreach Comments API
  slug: breakreach-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-comments-api-openapi.yml
- filename: breakreach-com-connect-links-api-openapi.yml
  format: yaml
  label: Breakreach Connect Links API
  slug: breakreach-com-connect-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-connect-links-api-openapi.yml
- filename: breakreach-com-dm-automations-api-openapi.yml
  format: yaml
  label: Breakreach Dm Automations API
  slug: breakreach-com-dm-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-dm-automations-api-openapi.yml
- filename: breakreach-com-inbox-api-openapi.yml
  format: yaml
  label: Breakreach Inbox API
  slug: breakreach-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-inbox-api-openapi.yml
- filename: breakreach-com-media-api-openapi.yml
  format: yaml
  label: Breakreach Media API
  slug: breakreach-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-media-api-openapi.yml
- filename: breakreach-com-next-slot-api-openapi.yml
  format: yaml
  label: Breakreach Next Slot API
  slug: breakreach-com-next-slot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-next-slot-api-openapi.yml
- filename: breakreach-com-performance-api-openapi.yml
  format: yaml
  label: Breakreach Performance API
  slug: breakreach-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-performance-api-openapi.yml
- filename: breakreach-com-pinterest-boards-api-openapi.yml
  format: yaml
  label: Breakreach Pinterest Boards API
  slug: breakreach-com-pinterest-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-pinterest-boards-api-openapi.yml
- filename: breakreach-com-post-insights-api-openapi.yml
  format: yaml
  label: Breakreach Post Insights API
  slug: breakreach-com-post-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-post-insights-api-openapi.yml
- filename: breakreach-com-posts-api-openapi.yml
  format: yaml
  label: Breakreach Posts API
  slug: breakreach-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-posts-api-openapi.yml
- filename: breakreach-com-workspaces-api-openapi.yml
  format: yaml
  label: Breakreach Workspaces API
  slug: breakreach-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breakreach-com/openapi/breakreach-com-workspaces-api-openapi.yml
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
  domain: breakreach.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 10 03:17:46 2027 GMT
  host: www.breakreach.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 05:19:41 2027 GMT
  host: api.breakreach.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Breakreach Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Breakreach, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Breakreach
provider_slug: breakreach-com
slug: breakreach-com-domain-security
source_filename: breakreach-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.breakreach.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:17:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.breakreach.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:19:41 2027 GMT\n  hsts: null\ndomains:\n- domain: breakreach.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/breakreach-com/security/breakreach-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Social Media
- Automation
- Scheduling
- Marketing
---

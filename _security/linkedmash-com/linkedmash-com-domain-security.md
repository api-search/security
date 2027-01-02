---
api_specs:
- filename: linkedmash-com-analytics-api-openapi.yml
  format: yaml
  label: LinkedMash Analytics API
  slug: linkedmash-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-analytics-api-openapi.yml
- filename: linkedmash-com-bookmarks-api-openapi.yml
  format: yaml
  label: LinkedMash Bookmarks API
  slug: linkedmash-com-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-bookmarks-api-openapi.yml
- filename: linkedmash-com-drafts-api-openapi.yml
  format: yaml
  label: LinkedMash Drafts API
  slug: linkedmash-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-drafts-api-openapi.yml
- filename: linkedmash-com-labels-api-openapi.yml
  format: yaml
  label: LinkedMash Labels API
  slug: linkedmash-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-labels-api-openapi.yml
- filename: linkedmash-com-media-api-openapi.yml
  format: yaml
  label: LinkedMash Media API
  slug: linkedmash-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-media-api-openapi.yml
- filename: linkedmash-com-queue-api-openapi.yml
  format: yaml
  label: LinkedMash Queue API
  slug: linkedmash-com-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-queue-api-openapi.yml
- filename: linkedmash-com-schedule-api-openapi.yml
  format: yaml
  label: LinkedMash Schedule API
  slug: linkedmash-com-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedmash-com/openapi/linkedmash-com-schedule-api-openapi.yml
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
  domain: linkedmash.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 14:50:18 2027 GMT
  host: www.linkedmash.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 03:38:03 2027 GMT
  host: api.linkedmash.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LinkedMash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LinkedMash, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LinkedMash
provider_slug: linkedmash-com
slug: linkedmash-com-domain-security
source_filename: linkedmash-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.linkedmash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:50:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.linkedmash.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:38:03 2027 GMT\n  hsts: null\ndomains:\n- domain: linkedmash.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linkedmash-com/security/linkedmash-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LinkedIn Integration
- Content Management
- Data Export
- AI Integration
- Productivity
---

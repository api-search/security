---
api_specs:
- filename: clipform-io-analytics-api-openapi.yml
  format: yaml
  label: Clipform Analytics API
  slug: clipform-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-analytics-api-openapi.yml
- filename: clipform-io-authentication-api-openapi.yml
  format: yaml
  label: Clipform Authentication API
  slug: clipform-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-authentication-api-openapi.yml
- filename: clipform-io-dynamic-links-api-openapi.yml
  format: yaml
  label: Clipform Dynamic Links API
  slug: clipform-io-dynamic-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-dynamic-links-api-openapi.yml
- filename: clipform-io-forms-api-openapi.yml
  format: yaml
  label: Clipform Forms API
  slug: clipform-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-forms-api-openapi.yml
- filename: clipform-io-integrations-api-openapi.yml
  format: yaml
  label: Clipform Integrations API
  slug: clipform-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-integrations-api-openapi.yml
- filename: clipform-io-node-media-api-openapi.yml
  format: yaml
  label: Clipform Node Media API
  slug: clipform-io-node-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-node-media-api-openapi.yml
- filename: clipform-io-nodes-api-openapi.yml
  format: yaml
  label: Clipform Nodes API
  slug: clipform-io-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-nodes-api-openapi.yml
- filename: clipform-io-tags-api-openapi.yml
  format: yaml
  label: Clipform Tags API
  slug: clipform-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-tags-api-openapi.yml
- filename: clipform-io-tracked-links-api-openapi.yml
  format: yaml
  label: Clipform Tracked Links API
  slug: clipform-io-tracked-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-tracked-links-api-openapi.yml
- filename: clipform-io-webhooks-api-openapi.yml
  format: yaml
  label: Clipform Webhooks API
  slug: clipform-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipform-io/openapi/clipform-io-webhooks-api-openapi.yml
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
  domain: clipform.io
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
- cert_expires: Jan 23 19:07:15 2027 GMT
  host: clipform.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 20:41:19 2027 GMT
  host: www.clipform.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 21:33:44 2027 GMT
  host: api.clipform.io
  hsts: true
  hsts_max_age: 15552000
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
name: Clipform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clipform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Clipform
provider_slug: clipform-io
slug: clipform-io-domain-security
source_filename: clipform-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clipform.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:07:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.clipform.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:41:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.clipform.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:33:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: clipform.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clipform-io/security/clipform-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Forms
- Form Builder
- Video
- Surveys
- Webhook
- MCP
- Lead Capture
---

---
api_specs:
- filename: shortkit-ad-configuration-api-openapi.yml
  format: yaml
  label: ShortKit Ad Configuration API
  slug: shortkit-ad-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortkit/openapi/shortkit-ad-configuration-api-openapi.yml
- filename: shortkit-analytics-api-openapi.yml
  format: yaml
  label: ShortKit Analytics API
  slug: shortkit-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortkit/openapi/shortkit-analytics-api-openapi.yml
- filename: shortkit-content-api-openapi.yml
  format: yaml
  label: ShortKit Content API
  slug: shortkit-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortkit/openapi/shortkit-content-api-openapi.yml
- filename: shortkit-live-streams-api-openapi.yml
  format: yaml
  label: ShortKit Live Streams API
  slug: shortkit-live-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortkit/openapi/shortkit-live-streams-api-openapi.yml
- filename: shortkit-surveys-api-openapi.yml
  format: yaml
  label: ShortKit Surveys API
  slug: shortkit-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortkit/openapi/shortkit-surveys-api-openapi.yml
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
  domain: shortkit.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 14:34:45 2027 GMT
  host: www.shortkit.dev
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
- cert_expires: Mar 17 14:34:45 2027 GMT
  host: api.shortkit.dev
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
name: ShortKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShortKit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ShortKit
provider_slug: shortkit
slug: shortkit-domain-security
source_filename: shortkit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shortkit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 14:34:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.shortkit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 14:34:45 2027 GMT\n  hsts: null\ndomains:\n- domain: shortkit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shortkit/security/shortkit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video
- Short-Form Video
- Video SDK
- Streaming
- Live Streaming
- Content Delivery
- Analytics
- Advertising
- Y Combinator
---

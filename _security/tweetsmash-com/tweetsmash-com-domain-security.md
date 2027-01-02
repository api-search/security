---
api_specs:
- filename: tweetsmash-com-bookmarks-api-openapi.yml
  format: yaml
  label: Tweetsmash Bookmarks API
  slug: tweetsmash-com-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-bookmarks-api-openapi.yml
- filename: tweetsmash-com-exports-api-openapi.yml
  format: yaml
  label: Tweetsmash Exports API
  slug: tweetsmash-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-exports-api-openapi.yml
- filename: tweetsmash-com-labels-api-openapi.yml
  format: yaml
  label: Tweetsmash Labels API
  slug: tweetsmash-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-labels-api-openapi.yml
- filename: tweetsmash-com-smart-views-api-openapi.yml
  format: yaml
  label: Tweetsmash Smart views API
  slug: tweetsmash-com-smart-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-smart-views-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tweetsmash.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Mar 14 17:52:58 2027 GMT
  host: www.tweetsmash.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 06:50:34 2027 GMT
  host: api.tweetsmash.com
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
name: Tweetsmash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tweetsmash, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Tweetsmash
provider_slug: tweetsmash-com
slug: tweetsmash-com-domain-security
source_filename: tweetsmash-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tweetsmash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 17:52:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tweetsmash.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:50:34 2027 GMT\n  hsts: null\ndomains:\n- domain: tweetsmash.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tweetsmash-com/security/tweetsmash-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Bookmarks
- XPlatform
- Artificial Intelligence
---

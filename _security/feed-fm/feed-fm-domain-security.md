---
api_specs:
- filename: feed-fm-v3-openapi.yml
  format: yaml
  label: Feed Radio API (v3) API
  slug: feed-radio-api-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feed-fm/openapi/_original/feed-fm-v3-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: feed.fm
  spf: true
hosts:
- cert_expires: Jan 12 19:24:47 2027 GMT
  host: www.feed.fm
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Feed.fm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feed.fm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Feed.fm
provider_slug: feed-fm
slug: feed-fm-domain-security
source_filename: feed-fm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.feed.fm\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 19:24:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: feed.fm\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feed-fm/security/feed-fm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- SDK
- Licensing
- Wellness
---

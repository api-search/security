---
api_specs:
- filename: music-story-artist-api-openapi.yml
  format: yaml
  label: Music Story Artist API
  slug: music-story-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/music-story/openapi/music-story-artist-api-openapi.yml
- filename: music-story-music-story-api-api-openapi.yml
  format: yaml
  label: Music Story Music Story API
  slug: music-story-music-story-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/music-story/openapi/music-story-music-story-api-api-openapi.yml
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
  domain: music-story.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  5 06:05:58 2027 GMT
  host: music-story.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 11:35:20 2027 GMT
  host: doc.music-story.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 18:06:22 2027 GMT
  host: api.v2.music-story.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Music Story Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Music Story, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Music Story
provider_slug: music-story
slug: music-story-domain-security
source_filename: music-story-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: music-story.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 06:05:58 2027 GMT\n  hsts: false\n- host: doc.music-story.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:35:20 2027 GMT\n  hsts: false\n- host: api.v2.music-story.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:06:22 2027 GMT\n  hsts: null\ndomains:\n- domain: music-story.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/music-story/security/music-story-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Music
- Metadata
- Services
---

---
api_specs:
- filename: artlist-album-api-openapi.yml
  format: yaml
  label: Artlist Album API
  slug: artlist-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-album-api-openapi.yml
- filename: artlist-artist-api-openapi.yml
  format: yaml
  label: Artlist Artist API
  slug: artlist-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-artist-api-openapi.yml
- filename: artlist-downloadable-api-openapi.yml
  format: yaml
  label: Artlist Downloadable API
  slug: artlist-downloadable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-downloadable-api-openapi.yml
- filename: artlist-song-api-openapi.yml
  format: yaml
  label: Artlist Song API
  slug: artlist-song-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-song-api-openapi.yml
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
  domain: artlist.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  8 14:49:22 2027 GMT
  host: artlist.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 11:40:06 2027 GMT
  host: developer.artlist.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 06:47:29 2027 GMT
  host: business.artlist.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Artlist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artlist, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Artlist
provider_slug: artlist
slug: artlist-domain-security
source_filename: artlist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: artlist.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:49:22 2027 GMT\n  hsts: null\n- host: developer.artlist.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:40:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: business.artlist.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:47:29 2027 GMT\n  hsts: null\ndomains:\n- domain: artlist.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  -\
  \ anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artlist/security/artlist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Music
- Audio
- Media
- Stock Media
- Content Licensing
- Creative Tools
- Search
- Generative AI
- Video
---

---
api_specs:
- filename: genius-account-api-openapi.yml
  format: yaml
  label: Genius Account API
  slug: genius-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-account-api-openapi.yml
- filename: genius-albums-api-openapi.yml
  format: yaml
  label: Genius Albums API
  slug: genius-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-albums-api-openapi.yml
- filename: genius-annotations-api-openapi.yml
  format: yaml
  label: Genius Annotations API
  slug: genius-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-annotations-api-openapi.yml
- filename: genius-artists-api-openapi.yml
  format: yaml
  label: Genius Artists API
  slug: genius-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-artists-api-openapi.yml
- filename: genius-referents-api-openapi.yml
  format: yaml
  label: Genius Referents API
  slug: genius-referents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-referents-api-openapi.yml
- filename: genius-search-api-openapi.yml
  format: yaml
  label: Genius Search API
  slug: genius-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-search-api-openapi.yml
- filename: genius-songs-api-openapi.yml
  format: yaml
  label: Genius Songs API
  slug: genius-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-songs-api-openapi.yml
- filename: genius-users-api-openapi.yml
  format: yaml
  label: Genius Users API
  slug: genius-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-users-api-openapi.yml
- filename: genius-web-pages-api-openapi.yml
  format: yaml
  label: Genius Web Pages API
  slug: genius-web-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-web-pages-api-openapi.yml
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
  domain: genius.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Feb  5 11:48:04 2027 GMT
  host: genius.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Feb  8 13:27:07 2027 GMT
  host: docs.genius.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 11:48:04 2027 GMT
  host: api.genius.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Genius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genius, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Genius
provider_slug: genius
slug: genius-domain-security
source_filename: genius-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  5 11:48:04 2027 GMT\n  hsts: false\n- host: docs.genius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:27:07 2027 GMT\n  hsts: false\n- host: api.genius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  5 11:48:04 2027 GMT\n  hsts: null\ndomains:\n- domain: genius.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n\
  \  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genius/security/genius-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Music
- Lyrics
- Annotation
- Crowdsourced
- Reference Data
- Public APIs
---

---
api_specs:
- filename: chess-com-clubs-api-openapi.yml
  format: yaml
  label: Chess.com Clubs API
  slug: chess-com-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-clubs-api-openapi.yml
- filename: chess-com-countries-api-openapi.yml
  format: yaml
  label: Chess.com Countries API
  slug: chess-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-countries-api-openapi.yml
- filename: chess-com-games-api-openapi.yml
  format: yaml
  label: Chess.com Games API
  slug: chess-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-games-api-openapi.yml
- filename: chess-com-leaderboards-api-openapi.yml
  format: yaml
  label: Chess.com Leaderboards API
  slug: chess-com-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-leaderboards-api-openapi.yml
- filename: chess-com-matches-api-openapi.yml
  format: yaml
  label: Chess.com Matches API
  slug: chess-com-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-matches-api-openapi.yml
- filename: chess-com-players-api-openapi.yml
  format: yaml
  label: Chess.com Players API
  slug: chess-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-players-api-openapi.yml
- filename: chess-com-puzzles-api-openapi.yml
  format: yaml
  label: Chess.com Puzzles API
  slug: chess-com-puzzles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-puzzles-api-openapi.yml
- filename: chess-com-streamers-api-openapi.yml
  format: yaml
  label: Chess.com Streamers API
  slug: chess-com-streamers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-streamers-api-openapi.yml
- filename: chess-com-titled-players-api-openapi.yml
  format: yaml
  label: Chess.com Titled Players API
  slug: chess-com-titled-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-titled-players-api-openapi.yml
- filename: chess-com-tournaments-api-openapi.yml
  format: yaml
  label: Chess.com Tournaments API
  slug: chess-com-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-tournaments-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chess.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Feb 10 10:31:45 2027 GMT
  host: www.chess.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 10 10:31:45 2027 GMT
  host: api.chess.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Chess.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chess.com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Chess.com
provider_slug: chess-com
slug: chess-com-domain-security
source_filename: chess-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chess.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:31:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.chess.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:31:45 2027 GMT\n  hsts: null\ndomains:\n- domain: chess.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chess-com/security/chess-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chess
- Gaming
- Online Games
- Sports
- Community
- Education
---

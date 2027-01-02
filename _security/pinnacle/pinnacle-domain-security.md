---
api_specs:
- filename: pinnacle-asyncapi.yml
  format: yaml
  label: Pinnacle Lines API
  slug: pinnacle-lines-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-asyncapi.yml
- filename: pinnacle-cancellationreasons-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Cancellationreasons API'
  slug: pinnacle-cancellationreasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-cancellationreasons-api-openapi.yml
- filename: pinnacle-currencies-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Currencies API'
  slug: pinnacle-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-currencies-api-openapi.yml
- filename: pinnacle-fixtures-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Fixtures API'
  slug: pinnacle-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-fixtures-api-openapi.yml
- filename: pinnacle-inrunning-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Inrunning API'
  slug: pinnacle-inrunning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-inrunning-api-openapi.yml
- filename: pinnacle-leagues-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Leagues API'
  slug: pinnacle-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-leagues-api-openapi.yml
- filename: pinnacle-line-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Line API'
  slug: pinnacle-line-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-line-api-openapi.yml
- filename: pinnacle-odds-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Odds API'
  slug: pinnacle-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-odds-api-openapi.yml
- filename: pinnacle-periods-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Periods API'
  slug: pinnacle-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-periods-api-openapi.yml
- filename: pinnacle-sports-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Sports API'
  slug: pinnacle-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-sports-api-openapi.yml
- filename: pinnacle-teaser-api-openapi.yml
  format: yaml
  label: ' Pinnacle Sports Betting Teaser API'
  slug: pinnacle-teaser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnacle/openapi/pinnacle-teaser-api-openapi.yml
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
  domain: pinnacle.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb  6 19:16:26 2027 GMT
  host: pinnacle.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 19:16:26 2027 GMT
  host: www.pinnacle.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 19:16:26 2027 GMT
  host: api.pinnacle.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Pinnacle Sports Betting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinnacle Sports Betting, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pinnacle Sports Betting
provider_slug: pinnacle
slug: pinnacle-domain-security
source_filename: pinnacle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinnacle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:16:26 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: www.pinnacle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:16:26 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.pinnacle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:16:26 2027 GMT\n  hsts: null\ndomains:\n- domain: pinnacle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n\
  \  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinnacle/security/pinnacle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gambling
- Sports Betting
---

---
api_specs:
- filename: giantbomb-characters-api-openapi.yml
  format: yaml
  label: Giant Bomb Characters API
  slug: giantbomb-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-characters-api-openapi.yml
- filename: giantbomb-companies-api-openapi.yml
  format: yaml
  label: Giant Bomb Companies API
  slug: giantbomb-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-companies-api-openapi.yml
- filename: giantbomb-franchises-api-openapi.yml
  format: yaml
  label: Giant Bomb Franchises API
  slug: giantbomb-franchises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-franchises-api-openapi.yml
- filename: giantbomb-games-api-openapi.yml
  format: yaml
  label: Giant Bomb Games API
  slug: giantbomb-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-games-api-openapi.yml
- filename: giantbomb-platforms-api-openapi.yml
  format: yaml
  label: Giant Bomb Platforms API
  slug: giantbomb-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-platforms-api-openapi.yml
- filename: giantbomb-releases-api-openapi.yml
  format: yaml
  label: Giant Bomb Releases API
  slug: giantbomb-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-releases-api-openapi.yml
- filename: giantbomb-reviews-api-openapi.yml
  format: yaml
  label: Giant Bomb Reviews API
  slug: giantbomb-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-reviews-api-openapi.yml
- filename: giantbomb-search-api-openapi.yml
  format: yaml
  label: Giant Bomb Search API
  slug: giantbomb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-search-api-openapi.yml
- filename: giantbomb-videos-api-openapi.yml
  format: yaml
  label: Giant Bomb Videos API
  slug: giantbomb-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giantbomb/openapi/giantbomb-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: giantbomb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 05:41:58 2027 GMT
  host: www.giantbomb.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Giant Bomb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Giant Bomb, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Giant Bomb
provider_slug: giantbomb
slug: giantbomb-domain-security
source_filename: giantbomb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.giantbomb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:41:58 2027 GMT\n  hsts: null\ndomains:\n- domain: giantbomb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/giantbomb/security/giantbomb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Entertainment
- Video Games
- Game Database
- Gaming
- Media
---

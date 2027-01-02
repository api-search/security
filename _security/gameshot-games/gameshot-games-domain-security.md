---
api_specs:
- filename: gameshot-games-agent-api-openapi.yml
  format: yaml
  label: Gameshot Agent API
  slug: gameshot-games-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-agent-api-openapi.yml
- filename: gameshot-games-dailies-api-openapi.yml
  format: yaml
  label: Gameshot Dailies API
  slug: gameshot-games-dailies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-dailies-api-openapi.yml
- filename: gameshot-games-hot-topics-api-openapi.yml
  format: yaml
  label: Gameshot Hot Topics API
  slug: gameshot-games-hot-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-hot-topics-api-openapi.yml
- filename: gameshot-games-items-api-openapi.yml
  format: yaml
  label: Gameshot Items API
  slug: gameshot-games-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-items-api-openapi.yml
- filename: gameshot-games-monthlies-api-openapi.yml
  format: yaml
  label: Gameshot Monthlies API
  slug: gameshot-games-monthlies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-monthlies-api-openapi.yml
- filename: gameshot-games-selected-api-openapi.yml
  format: yaml
  label: Gameshot Selected API
  slug: gameshot-games-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-selected-api-openapi.yml
- filename: gameshot-games-stories-api-openapi.yml
  format: yaml
  label: Gameshot Stories API
  slug: gameshot-games-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-stories-api-openapi.yml
- filename: gameshot-games-weeklies-api-openapi.yml
  format: yaml
  label: Gameshot Weeklies API
  slug: gameshot-games-weeklies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameshot-games/openapi/gameshot-games-weeklies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gameshot.games
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 23:17:50 2027 GMT
  host: gameshot.games
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gameshot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gameshot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Gameshot
provider_slug: gameshot-games
slug: gameshot-games-domain-security
source_filename: gameshot-games-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gameshot.games\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:17:50 2027 GMT\n  hsts: false\ndomains:\n- domain: gameshot.games\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gameshot-games/security/gameshot-games-domain-security.yml
summary_line: TLSv1.3
tags:
- Gaming
- News
- Media
- Community
- Aggregator
---

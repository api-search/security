---
api_specs:
- filename: epic-games-achievements-api-openapi.yml
  format: yaml
  label: Epic Games Achievements API
  slug: epic-games-achievements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-achievements-api-openapi.yml
- filename: epic-games-auth-api-openapi.yml
  format: yaml
  label: Epic Games Auth API
  slug: epic-games-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-auth-api-openapi.yml
- filename: epic-games-connect-api-openapi.yml
  format: yaml
  label: Epic Games Connect API
  slug: epic-games-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-connect-api-openapi.yml
- filename: epic-games-ecom-api-openapi.yml
  format: yaml
  label: Epic Games Ecom API
  slug: epic-games-ecom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-ecom-api-openapi.yml
- filename: epic-games-leaderboards-api-openapi.yml
  format: yaml
  label: Epic Games Leaderboards API
  slug: epic-games-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-leaderboards-api-openapi.yml
- filename: epic-games-playerdatastorage-api-openapi.yml
  format: yaml
  label: Epic Games PlayerDataStorage API
  slug: epic-games-playerdatastorage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-playerdatastorage-api-openapi.yml
- filename: epic-games-sanctions-api-openapi.yml
  format: yaml
  label: Epic Games Sanctions API
  slug: epic-games-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-sanctions-api-openapi.yml
- filename: epic-games-stats-api-openapi.yml
  format: yaml
  label: Epic Games Stats API
  slug: epic-games-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-stats-api-openapi.yml
- filename: epic-games-titlestorage-api-openapi.yml
  format: yaml
  label: Epic Games TitleStorage API
  slug: epic-games-titlestorage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epic-games/openapi/epic-games-titlestorage-api-openapi.yml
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
  domain: epicgames.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - miro
  - openai
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: epicgames.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 03:59:46 2027 GMT
  host: www.epicgames.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 05:33:30 2027 GMT
  host: dev.epicgames.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 18:44:01 2027 GMT
  host: api.epicgames.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Epic Games Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Epic Games, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Epic Games
provider_slug: epic-games
slug: epic-games-domain-security
source_filename: epic-games-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.epicgames.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:59:46 2027 GMT\n  hsts: null\n- host: dev.epicgames.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:33:30 2027 GMT\n  hsts: false\n- host: api.epicgames.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:44:01 2027 GMT\n  hsts: null\ndomains:\n- domain: epicgames.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: epicgames.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epic-games/security/epic-games-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Achievements
- Anti-Cheat
- Cross-Platform
- EOS
- Epic Online Services
- Game Backend
- Game Development
- Games
- Identity
- Lobby
- Matchmaking
- Multiplayer
- Sessions
- Unreal Engine
- Voice
- Video Games
- Gaming
---

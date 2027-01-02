---
api_specs:
- filename: nakama-asyncapi.yml
  format: yaml
  label: Nakama Realtime Socket API
  slug: nakama-realtime-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/nakama/asyncapi/nakama-asyncapi.yml
- filename: nakama-account-api-openapi.yml
  format: yaml
  label: Nakama Account API
  slug: nakama-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-account-api-openapi.yml
- filename: nakama-authentication-api-openapi.yml
  format: yaml
  label: Nakama Authentication API
  slug: nakama-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-authentication-api-openapi.yml
- filename: nakama-friends-api-openapi.yml
  format: yaml
  label: Nakama Friends API
  slug: nakama-friends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-friends-api-openapi.yml
- filename: nakama-groups-api-openapi.yml
  format: yaml
  label: Nakama Groups API
  slug: nakama-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-groups-api-openapi.yml
- filename: nakama-leaderboards-api-openapi.yml
  format: yaml
  label: Nakama Leaderboards API
  slug: nakama-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-leaderboards-api-openapi.yml
- filename: nakama-notifications-api-openapi.yml
  format: yaml
  label: Nakama Notifications API
  slug: nakama-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-notifications-api-openapi.yml
- filename: nakama-rpc-api-openapi.yml
  format: yaml
  label: Nakama RPC API
  slug: nakama-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-rpc-api-openapi.yml
- filename: nakama-storage-api-openapi.yml
  format: yaml
  label: Nakama Storage API
  slug: nakama-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-storage-api-openapi.yml
- filename: nakama-tournaments-api-openapi.yml
  format: yaml
  label: Nakama Tournaments API
  slug: nakama-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nakama/openapi/nakama-tournaments-api-openapi.yml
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
  dnssec_validated: false
  domain: heroiclabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: heroiclabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nakama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nakama, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Nakama
provider_slug: nakama
slug: nakama-domain-security
source_filename: nakama-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heroiclabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: false\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: heroiclabs.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nakama/security/nakama-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Gaming
- Game Backend
- Backend
- Real-Time
- Multiplayer
- Matchmaking
- Leaderboards
- Social
- Open Source
---

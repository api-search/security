---
api_specs:
- filename: heroiclabs-nakama-api-openapi.yml
  format: yaml
  label: Nakama API
  slug: nakama-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroiclabs/openapi/heroiclabs-nakama-api-openapi.yml
- filename: heroiclabs-console-api-openapi.yml
  format: yaml
  label: Heroic Labs Console API
  slug: heroiclabs-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroiclabs/openapi/heroiclabs-console-api-openapi.yml
- filename: heroiclabs-rpc-api-openapi.yml
  format: yaml
  label: Heroic Labs Rpc API
  slug: heroiclabs-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroiclabs/openapi/heroiclabs-rpc-api-openapi.yml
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
- host: api.heroiclabs.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Heroic Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heroic Labs, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Heroic Labs
provider_slug: heroiclabs
slug: heroiclabs-domain-security
source_filename: heroiclabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heroiclabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: false\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\n- host: api.heroiclabs.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: heroiclabs.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heroiclabs/security/heroiclabs-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Game Backend
- Multiplayer
- Real-Time
- WebSocket
- Matchmaking
- Leaderboards
- Social Gaming
- Open Source
- LiveOps
- gRPC
---

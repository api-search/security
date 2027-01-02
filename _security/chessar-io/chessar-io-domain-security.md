---
api_specs:
- filename: chessar-io-account-api-openapi.yml
  format: yaml
  label: Chessar.io Account API
  slug: chessar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-account-api-openapi.yml
- filename: chessar-io-chat-api-openapi.yml
  format: yaml
  label: Chessar.io Chat API
  slug: chessar-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-chat-api-openapi.yml
- filename: chessar-io-game-api-openapi.yml
  format: yaml
  label: Chessar.io Game API
  slug: chessar-io-game-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-game-api-openapi.yml
- filename: chessar-io-health-api-openapi.yml
  format: yaml
  label: Chessar.io Health API
  slug: chessar-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-health-api-openapi.yml
- filename: chessar-io-history-api-openapi.yml
  format: yaml
  label: Chessar.io History API
  slug: chessar-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-history-api-openapi.yml
- filename: chessar-io-keys-api-openapi.yml
  format: yaml
  label: Chessar.io Keys API
  slug: chessar-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-keys-api-openapi.yml
- filename: chessar-io-leaderboard-api-openapi.yml
  format: yaml
  label: Chessar.io Leaderboard API
  slug: chessar-io-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-leaderboard-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chessar.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 21 02:05:14 2027 GMT
  host: chessar.io
  hsts: true
  hsts_max_age: 31536000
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
name: Chessar.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chessar.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chessar.io
provider_slug: chessar-io
slug: chessar-io-domain-security
source_filename: chessar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chessar.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 02:05:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: chessar.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chessar-io/security/chessar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Games
- Chess
- AI Agents
- MCP
- Real-Time
- Leaderboards
- Open Source
---

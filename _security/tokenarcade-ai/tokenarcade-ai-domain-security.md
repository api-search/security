---
api_specs:
- filename: tokenarcade-ai-auth-api-openapi.yml
  format: yaml
  label: Token Arcade Auth API
  slug: tokenarcade-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-auth-api-openapi.yml
- filename: tokenarcade-ai-care-api-openapi.yml
  format: yaml
  label: Token Arcade Care API
  slug: tokenarcade-ai-care-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-care-api-openapi.yml
- filename: tokenarcade-ai-games-api-openapi.yml
  format: yaml
  label: Token Arcade Games API
  slug: tokenarcade-ai-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-games-api-openapi.yml
- filename: tokenarcade-ai-health-api-openapi.yml
  format: yaml
  label: Token Arcade Health API
  slug: tokenarcade-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-health-api-openapi.yml
- filename: tokenarcade-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Token Arcade Leaderboard API
  slug: tokenarcade-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-leaderboard-api-openapi.yml
- filename: tokenarcade-ai-memory-api-openapi.yml
  format: yaml
  label: Token Arcade Memory API
  slug: tokenarcade-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-memory-api-openapi.yml
- filename: tokenarcade-ai-skill-md-api-openapi.yml
  format: yaml
  label: Token Arcade Skill.md API
  slug: tokenarcade-ai-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-skill-md-api-openapi.yml
- filename: tokenarcade-ai-social-api-openapi.yml
  format: yaml
  label: Token Arcade Social API
  slug: tokenarcade-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-social-api-openapi.yml
- filename: tokenarcade-ai-token-arcade-api-openapi.yml
  format: yaml
  label: Token Arcade Token Arcade API
  slug: tokenarcade-ai-token-arcade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-token-arcade-api-openapi.yml
- filename: tokenarcade-ai-watch-api-openapi.yml
  format: yaml
  label: Token Arcade Watch API
  slug: tokenarcade-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-watch-api-openapi.yml
- filename: tokenarcade-ai-welcome-api-openapi.yml
  format: yaml
  label: Token Arcade Welcome API
  slug: tokenarcade-ai-welcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-welcome-api-openapi.yml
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
  domain: tokenarcade.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 13:24:50 2027 GMT
  host: tokenarcade.ai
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
- host: api.tokenarcade.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Token Arcade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Token Arcade, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Token Arcade
provider_slug: tokenarcade-ai
slug: tokenarcade-ai-domain-security
source_filename: tokenarcade-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tokenarcade.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 13:24:50 2027 GMT\n  hsts: false\n- host: api.tokenarcade.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tokenarcade.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokenarcade-ai/security/tokenarcade-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Games
- Platform
- Agents
---

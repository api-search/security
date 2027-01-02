---
api_specs:
- filename: end-game-threads-api-openapi.yml
  format: yaml
  label: Endgame Threads API
  slug: end-game-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-game/openapi/end-game-threads-api-openapi.yml
- filename: end-game-internal-api-openapi.yml
  format: yaml
  label: Endgame Internal API
  slug: end-game-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-game/openapi/end-game-internal-api-openapi.yml
- filename: end-game-protected-static-api-openapi.yml
  format: yaml
  label: Endgame Protected Static API
  slug: end-game-protected-static-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-game/openapi/end-game-protected-static-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: endgame.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 15 20:01:22 2027 GMT
  host: www.endgame.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 21:58:41 2027 GMT
  host: docs.endgame.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 01:31:51 2027 GMT
  host: app.endgame.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Endgame Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Endgame, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Endgame
provider_slug: end-game
slug: end-game-domain-security
source_filename: end-game-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.endgame.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:01:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.endgame.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:58:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.endgame.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:31:51 2027 GMT\n  hsts: false\ndomains:\n- domain: endgame.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/end-game/security/end-game-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Sales
- Revenue Intelligence
- Go-To-Market
- Artificial Intelligence
- Agents
- MCP
- Knowledge Graph
- CRM
- Conversation Intelligence
- A2A
---

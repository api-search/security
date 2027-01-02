---
api_specs:
- filename: entri-games-bar-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Bar API
  slug: entri-games-bar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-bar-api-openapi.yml
- filename: entri-games-catalog-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Catalog API
  slug: entri-games-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-catalog-api-openapi.yml
- filename: entri-games-chats-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Chats API
  slug: entri-games-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-chats-api-openapi.yml
- filename: entri-games-companies-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Companies API
  slug: entri-games-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-companies-api-openapi.yml
- filename: entri-games-context-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Context API
  slug: entri-games-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-context-api-openapi.yml
- filename: entri-games-events-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Events API
  slug: entri-games-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-events-api-openapi.yml
- filename: entri-games-inbox-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Inbox API
  slug: entri-games-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-inbox-api-openapi.yml
- filename: entri-games-interview-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Interview API
  slug: entri-games-interview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-interview-api-openapi.yml
- filename: entri-games-leads-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Leads API
  slug: entri-games-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-leads-api-openapi.yml
- filename: entri-games-me-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Me API
  slug: entri-games-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-me-api-openapi.yml
- filename: entri-games-operations-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Operations API
  slug: entri-games-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-operations-api-openapi.yml
- filename: entri-games-people-api-openapi.yml
  format: yaml
  label: Геймдев Таверна People API
  slug: entri-games-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-people-api-openapi.yml
- filename: entri-games-profile-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Profile API
  slug: entri-games-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-profile-api-openapi.yml
- filename: entri-games-projects-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Projects API
  slug: entri-games-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-projects-api-openapi.yml
- filename: entri-games-quests-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Quests API
  slug: entri-games-quests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-quests-api-openapi.yml
- filename: entri-games-suggestions-api-openapi.yml
  format: yaml
  label: Геймдев Таверна Suggestions API
  slug: entri-games-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entri-games/openapi/entri-games-suggestions-api-openapi.yml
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
  domain: entri.games
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 03:30:08 2027 GMT
  host: entri.games
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Геймдев Таверна Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Геймдев Таверна, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Геймдев Таверна
provider_slug: entri-games
slug: entri-games-domain-security
source_filename: entri-games-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: entri.games\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 03:30:08 2027 GMT\n  hsts: false\ndomains:\n- domain: entri.games\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/entri-games/security/entri-games-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Game Development
- Platform
- Community
- AI Agents
- Russian
---

---
api_specs:
- filename: playfab-client-swagger.yml
  format: yaml
  label: PlayFab Client API
  slug: playfab-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-client-swagger.yml
- filename: playfab-server-swagger.yml
  format: yaml
  label: PlayFab Server API
  slug: playfab-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-server-swagger.yml
- filename: playfab-admin-swagger.yml
  format: yaml
  label: PlayFab Admin API
  slug: playfab-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-admin-swagger.yml
- filename: playfab-authentication-swagger.yml
  format: yaml
  label: PlayFab Authentication API
  slug: playfab-entity-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-authentication-swagger.yml
- filename: playfab-cloudscript-swagger.yml
  format: yaml
  label: PlayFab CloudScript API
  slug: playfab-cloudscript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-cloudscript-swagger.yml
- filename: playfab-multiplayer-swagger.yml
  format: yaml
  label: PlayFab Multiplayer API
  slug: playfab-multiplayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-multiplayer-swagger.yml
- filename: playfab-economy-swagger.yml
  format: yaml
  label: PlayFab Economy (Catalog / Inventory) API
  slug: playfab-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-economy-swagger.yml
- filename: playfab-data-swagger.yml
  format: yaml
  label: PlayFab Data API
  slug: playfab-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-data-swagger.yml
- filename: playfab-groups-swagger.yml
  format: yaml
  label: PlayFab Groups API
  slug: playfab-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-groups-swagger.yml
- filename: playfab-profiles-swagger.yml
  format: yaml
  label: PlayFab Profiles API
  slug: playfab-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-profiles-swagger.yml
- filename: playfab-events-swagger.yml
  format: yaml
  label: PlayFab Events API
  slug: playfab-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-events-swagger.yml
- filename: playfab-insights-swagger.yml
  format: yaml
  label: PlayFab Insights API
  slug: playfab-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-insights-swagger.yml
- filename: playfab-localization-swagger.yml
  format: yaml
  label: PlayFab Localization API
  slug: playfab-localization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-localization-swagger.yml
- filename: playfab-addon-swagger.yml
  format: yaml
  label: PlayFab Addon API
  slug: playfab-addon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-addon-swagger.yml
- filename: playfab-experimentation-swagger.yml
  format: yaml
  label: PlayFab Experimentation API
  slug: playfab-experimentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-experimentation-swagger.yml
- filename: playfab-leaderboards-swagger.yml
  format: yaml
  label: PlayFab Leaderboards API
  slug: playfab-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-leaderboards-swagger.yml
- filename: playfab-progression-swagger.yml
  format: yaml
  label: PlayFab Progression API
  slug: playfab-progression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-progression-swagger.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "microsoft.com"
  - 128 contactemail "caarecordaware@microsoft.com"
  - 0 iodef "mailto:caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: playfab.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jun 26 13:56:11 2027 GMT
  host: playfab.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 14:17:12 2027 GMT
  host: developer.playfab.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PlayFab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlayFab, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PlayFab
provider_slug: playfab
slug: playfab-domain-security
source_filename: playfab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playfab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 13:56:11 2027 GMT\n  hsts: false\n- host: developer.playfab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 14:17:12 2027 GMT\n  hsts: null\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: playfab.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"microsoft.com\"\n  - 128 contactemail \"caarecordaware@microsoft.com\"\n  - 0 iodef \"mailto:caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playfab/security/playfab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Microsoft Azure
- Backend
- Backend-as-a-Service
- Cloud Script
- Economy
- Game Backend
- Game Development
- Games
- Leaderboards
- Matchmaking
- Microsoft
- Multiplayer
- PlayFab
- REST
---

---
api_specs:
- filename: gameye-artifacts-api-openapi.yml
  format: yaml
  label: Gameye Artifacts API
  slug: gameye-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-artifacts-api-openapi.yml
- filename: gameye-available-location-api-openapi.yml
  format: yaml
  label: Gameye Available Location API
  slug: gameye-available-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-available-location-api-openapi.yml
- filename: gameye-logs-api-openapi.yml
  format: yaml
  label: Gameye Logs API
  slug: gameye-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-logs-api-openapi.yml
- filename: gameye-session-api-openapi.yml
  format: yaml
  label: Gameye Session API
  slug: gameye-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-session-api-openapi.yml
- filename: gameye-tag-api-openapi.yml
  format: yaml
  label: Gameye Tag API
  slug: gameye-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-tag-api-openapi.yml
- filename: gameye-application-api-openapi.yml
  format: yaml
  label: Gameye Application API
  slug: gameye-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-application-api-openapi.yml
- filename: gameye-region-api-openapi.yml
  format: yaml
  label: Gameye Region API
  slug: gameye-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-region-api-openapi.yml
- filename: gameye-token-api-openapi.yml
  format: yaml
  label: Gameye Token API
  slug: gameye-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameye/openapi/gameye-token-api-openapi.yml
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
  domain: gameye.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gameye.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 18:18:53 2027 GMT
  host: gameye.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 11 14:11:09 2027 GMT
  host: api.production-gameye.gameye.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 12:08:58 2027 GMT
  host: api.sandbox-gameye.gameye.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gameye Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gameye, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gameye
provider_slug: gameye
slug: gameye-domain-security
source_filename: gameye-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gameye.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:18:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.production-gameye.gameye.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:11:09 2027 GMT\n  hsts: null\n- host: api.sandbox-gameye.gameye.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:08:58 2027 GMT\n  hsts: null\ndomains:\n- domain: gameye.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gameye.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gameye/security/gameye-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Game Server Hosting
- Game Server Orchestration
- Multiplayer
- Containers
- Infrastructure
- Gaming
- Edge Computing
- DevOps
---

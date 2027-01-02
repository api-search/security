---
api_specs:
- filename: accelbyte-achievement-api-openapi.yml
  format: yaml
  label: AccelByte Achievement API
  slug: accelbyte-achievement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-achievement-api-openapi.yml
- filename: accelbyte-basic-api-openapi.yml
  format: yaml
  label: AccelByte Basic API
  slug: accelbyte-basic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-basic-api-openapi.yml
- filename: accelbyte-cloud-save-api-openapi.yml
  format: yaml
  label: AccelByte Cloud Save API
  slug: accelbyte-cloud-save-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-cloud-save-api-openapi.yml
- filename: accelbyte-dsmc-api-openapi.yml
  format: yaml
  label: AccelByte DSMC API
  slug: accelbyte-dsmc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-dsmc-api-openapi.yml
- filename: accelbyte-game-telemetry-api-openapi.yml
  format: yaml
  label: AccelByte Game Telemetry API
  slug: accelbyte-game-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-game-telemetry-api-openapi.yml
- filename: accelbyte-iam-api-openapi.yml
  format: yaml
  label: AccelByte IAM API
  slug: accelbyte-iam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-iam-api-openapi.yml
- filename: accelbyte-leaderboard-api-openapi.yml
  format: yaml
  label: AccelByte Leaderboard API
  slug: accelbyte-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-leaderboard-api-openapi.yml
- filename: accelbyte-matchmaking-api-openapi.yml
  format: yaml
  label: AccelByte Matchmaking API
  slug: accelbyte-matchmaking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-matchmaking-api-openapi.yml
- filename: accelbyte-platform-api-openapi.yml
  format: yaml
  label: AccelByte Platform API
  slug: accelbyte-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-platform-api-openapi.yml
- filename: accelbyte-season-pass-api-openapi.yml
  format: yaml
  label: AccelByte Season Pass API
  slug: accelbyte-season-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-season-pass-api-openapi.yml
- filename: accelbyte-session-api-openapi.yml
  format: yaml
  label: AccelByte Session API
  slug: accelbyte-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-session-api-openapi.yml
- filename: accelbyte-statistics-api-openapi.yml
  format: yaml
  label: AccelByte Statistics API
  slug: accelbyte-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-statistics-api-openapi.yml
- filename: accelbyte-ugc-api-openapi.yml
  format: yaml
  label: AccelByte UGC API
  slug: accelbyte-ugc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelbyte/openapi/accelbyte-ugc-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: accelbyte.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: accelbyte.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: docs.accelbyte.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: demo.accelbyte.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AccelByte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AccelByte, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AccelByte
provider_slug: accelbyte
slug: accelbyte-domain-security
source_filename: accelbyte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: accelbyte.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\n- host: docs.accelbyte.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\n- host: demo.accelbyte.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: accelbyte.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accelbyte/security/accelbyte-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Gaming
- Backend
- Backend-as-a-Service
- Live Services
- Player Accounts
- Commerce
---

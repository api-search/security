---
api_specs:
- filename: pacevault-dev-games-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Games API
  slug: pacevault-dev-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-games-api-openapi.yml
- filename: pacevault-dev-lines-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Lines API
  slug: pacevault-dev-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-lines-api-openapi.yml
- filename: pacevault-dev-signals-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Signals API
  slug: pacevault-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-signals-api-openapi.yml
- filename: pacevault-dev-account-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Account API
  slug: pacevault-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-account-api-openapi.yml
- filename: pacevault-dev-agent-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Agent API
  slug: pacevault-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-agent-api-openapi.yml
- filename: pacevault-dev-box-scores-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Box scores API
  slug: pacevault-dev-box-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-box-scores-api-openapi.yml
- filename: pacevault-dev-free-account-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Free & account API
  slug: pacevault-dev-free-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-free-account-api-openapi.yml
- filename: pacevault-dev-games-archive-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Games archive API
  slug: pacevault-dev-games-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-games-archive-api-openapi.yml
- filename: pacevault-dev-markets-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Markets API
  slug: pacevault-dev-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-markets-api-openapi.yml
- filename: pacevault-dev-realtime-api-openapi.yml
  format: yaml
  label: PaceVault — Basketball Data API Realtime API
  slug: pacevault-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacevault-dev/openapi/pacevault-dev-realtime-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pacevault.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 11:37:46 2027 GMT
  host: pacevault.dev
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
- cert_expires: Feb 17 11:57:51 2027 GMT
  host: api.pacevault.dev
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PaceVault — Basketball Data API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PaceVault — Basketball Data API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PaceVault — Basketball Data API
provider_slug: pacevault-dev
slug: pacevault-dev-domain-security
source_filename: pacevault-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pacevault.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:37:46 2027 GMT\n  hsts: false\n- host: api.pacevault.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:57:51 2027 GMT\n  hsts: null\ndomains:\n- domain: pacevault.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pacevault-dev/security/pacevault-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Basketball
- Data
- Sports
- Basketball Data
- Sports API
- Historical Data
- Live Scores
- Betting
- Developer Tools
- API Pricing
---

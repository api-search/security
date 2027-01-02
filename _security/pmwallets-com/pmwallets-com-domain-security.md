---
api_specs:
- filename: pmwallets-com-account-api-openapi.yml
  format: yaml
  label: PMWallets Account API
  slug: pmwallets-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-account-api-openapi.yml
- filename: pmwallets-com-board-api-openapi.yml
  format: yaml
  label: PMWallets Board API
  slug: pmwallets-com-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-board-api-openapi.yml
- filename: pmwallets-com-exports-api-openapi.yml
  format: yaml
  label: PMWallets Exports API
  slug: pmwallets-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-exports-api-openapi.yml
- filename: pmwallets-com-plans-api-openapi.yml
  format: yaml
  label: PMWallets Plans API
  slug: pmwallets-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-plans-api-openapi.yml
- filename: pmwallets-com-push-api-openapi.yml
  format: yaml
  label: PMWallets Push API
  slug: pmwallets-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-push-api-openapi.yml
- filename: pmwallets-com-signals-api-openapi.yml
  format: yaml
  label: PMWallets Signals API
  slug: pmwallets-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-signals-api-openapi.yml
- filename: pmwallets-com-status-api-openapi.yml
  format: yaml
  label: PMWallets Status API
  slug: pmwallets-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-status-api-openapi.yml
- filename: pmwallets-com-unlocks-api-openapi.yml
  format: yaml
  label: PMWallets Unlocks API
  slug: pmwallets-com-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-unlocks-api-openapi.yml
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
  domain: pmwallets.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 02:58:02 2027 GMT
  host: pmwallets.com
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
- cert_expires: Feb 15 07:02:25 2027 GMT
  host: api.pmwallets.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PMWallets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PMWallets, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PMWallets
provider_slug: pmwallets-com
slug: pmwallets-com-domain-security
source_filename: pmwallets-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pmwallets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:58:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pmwallets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:02:25 2027 GMT\n  hsts: null\ndomains:\n- domain: pmwallets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pmwallets-com/security/pmwallets-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Polymarket
- Leaderboards
- Cryptocurrency
- Finance
---

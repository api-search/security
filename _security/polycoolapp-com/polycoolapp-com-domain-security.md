---
api_specs:
- filename: polycoolapp-com-arbitrage-api-openapi.yml
  format: yaml
  label: Polycool Arbitrage API
  slug: polycoolapp-com-arbitrage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-arbitrage-api-openapi.yml
- filename: polycoolapp-com-brief-api-openapi.yml
  format: yaml
  label: Polycool Brief API
  slug: polycoolapp-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-brief-api-openapi.yml
- filename: polycoolapp-com-leaderboard-api-openapi.yml
  format: yaml
  label: Polycool Leaderboard API
  slug: polycoolapp-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-leaderboard-api-openapi.yml
- filename: polycoolapp-com-smart-money-api-openapi.yml
  format: yaml
  label: Polycool Smart Money API
  slug: polycoolapp-com-smart-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-smart-money-api-openapi.yml
- filename: polycoolapp-com-stats-api-openapi.yml
  format: yaml
  label: Polycool Stats API
  slug: polycoolapp-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-stats-api-openapi.yml
- filename: polycoolapp-com-top-traders-api-openapi.yml
  format: yaml
  label: Polycool Top Traders API
  slug: polycoolapp-com-top-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-top-traders-api-openapi.yml
- filename: polycoolapp-com-traders-api-openapi.yml
  format: yaml
  label: Polycool Traders API
  slug: polycoolapp-com-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-traders-api-openapi.yml
- filename: polycoolapp-com-whale-trades-api-openapi.yml
  format: yaml
  label: Polycool Whale Trades API
  slug: polycoolapp-com-whale-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-whale-trades-api-openapi.yml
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
  domain: polycoolapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 19:44:43 2027 GMT
  host: polycoolapp.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Polycool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polycool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Polycool
provider_slug: polycoolapp-com
slug: polycoolapp-com-domain-security
source_filename: polycoolapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polycoolapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:44:43 2027 GMT\n  hsts: false\ndomains:\n- domain: polycoolapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polycoolapp-com/security/polycoolapp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Trading
- Mobile App
- Polymarket
---

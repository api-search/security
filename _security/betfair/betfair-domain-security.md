---
api_specs:
- filename: betfair-asyncapi.yml
  format: yaml
  label: Betfair Exchange Stream API
  slug: betfair-exchange-stream-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/betfair/asyncapi/betfair-asyncapi.yml
- filename: betfair-accounts-api-openapi.yml
  format: yaml
  label: Betfair Accounts API
  slug: betfair-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betfair/openapi/betfair-accounts-api-openapi.yml
- filename: betfair-betting-api-openapi.yml
  format: yaml
  label: Betfair Betting API
  slug: betfair-betting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betfair/openapi/betfair-betting-api-openapi.yml
- filename: betfair-heartbeat-api-openapi.yml
  format: yaml
  label: Betfair Heartbeat API
  slug: betfair-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betfair/openapi/betfair-heartbeat-api-openapi.yml
- filename: betfair-historic-data-api-openapi.yml
  format: yaml
  label: Betfair Historic Data API
  slug: betfair-historic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betfair/openapi/betfair-historic-data-api-openapi.yml
- filename: betfair-identity-api-openapi.yml
  format: yaml
  label: Betfair Identity API
  slug: betfair-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betfair/openapi/betfair-identity-api-openapi.yml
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
  domain: betfair.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - dropbox
  - google
  - miro
hosts:
- cert_expires: Mar  8 17:48:37 2027 GMT
  host: www.betfair.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 12:22:07 2027 GMT
  host: docs.developer.betfair.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  6 15:25:59 2027 GMT
  host: stream-api.betfair.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Betfair Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Betfair, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Betfair
provider_slug: betfair
slug: betfair-domain-security
source_filename: betfair-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.betfair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:48:37 2027 GMT\n  hsts: null\n- host: docs.developer.betfair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:22:07 2027 GMT\n  hsts: null\n- host: stream-api.betfair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  6 15:25:59 2027 GMT\n  hsts: null\ndomains:\n- domain: betfair.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/betfair/security/betfair-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Betting Exchange
- Sports Betting
- Wagering
- Trading
- Market Data
- JSON-RPC
- Streaming
- Sports
---

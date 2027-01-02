---
api_specs:
- filename: helious-io-agent-sign-in-and-a2a-api-openapi.yml
  format: yaml
  label: Helious Agent sign-in and A2A API
  slug: helious-io-agent-sign-in-and-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-agent-sign-in-and-a2a-api-openapi.yml
- filename: helious-io-ask-helious-api-openapi.yml
  format: yaml
  label: Helious Ask Helious API
  slug: helious-io-ask-helious-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-ask-helious-api-openapi.yml
- filename: helious-io-boards-api-openapi.yml
  format: yaml
  label: Helious Boards API
  slug: helious-io-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-boards-api-openapi.yml
- filename: helious-io-economic-data-api-openapi.yml
  format: yaml
  label: Helious Economic data API
  slug: helious-io-economic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-economic-data-api-openapi.yml
- filename: helious-io-news-and-feed-api-openapi.yml
  format: yaml
  label: Helious News and feed API
  slug: helious-io-news-and-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-news-and-feed-api-openapi.yml
- filename: helious-io-rates-and-curve-api-openapi.yml
  format: yaml
  label: Helious Rates and curve API
  slug: helious-io-rates-and-curve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-rates-and-curve-api-openapi.yml
- filename: helious-io-reference-api-openapi.yml
  format: yaml
  label: Helious Reference API
  slug: helious-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-reference-api-openapi.yml
- filename: helious-io-series-api-openapi.yml
  format: yaml
  label: Helious Series API
  slug: helious-io-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-series-api-openapi.yml
- filename: helious-io-the-fed-api-openapi.yml
  format: yaml
  label: Helious The Fed API
  slug: helious-io-the-fed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-the-fed-api-openapi.yml
- filename: helious-io-the-squawk-api-openapi.yml
  format: yaml
  label: Helious The squawk API
  slug: helious-io-the-squawk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-the-squawk-api-openapi.yml
- filename: helious-io-treasury-auctions-api-openapi.yml
  format: yaml
  label: Helious Treasury auctions API
  slug: helious-io-treasury-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-treasury-auctions-api-openapi.yml
- filename: helious-io-your-key-api-openapi.yml
  format: yaml
  label: Helious Your key API
  slug: helious-io-your-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helious-io/openapi/helious-io-your-key-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: helious.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: helious.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 15:11:17 2027 GMT
  host: helious.io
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
- cert_expires: Jan 28 11:53:49 2027 GMT
  host: api.helious.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Helious Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Helious, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Helious
provider_slug: helious-io
slug: helious-io-domain-security
source_filename: helious-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helious.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 15:11:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.helious.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:53:49 2027 GMT\n  hsts: null\ndomains:\n- domain: helious.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: helious.io\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/helious-io/security/helious-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Market Data
- News
- Economic Calendar
- Treasury
---

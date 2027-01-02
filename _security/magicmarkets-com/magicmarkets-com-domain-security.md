---
api_specs:
- filename: magicmarkets-com-account-api-openapi.yml
  format: yaml
  label: MagicMarkets Account API
  slug: magicmarkets-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmarkets-com/openapi/magicmarkets-com-account-api-openapi.yml
- filename: magicmarkets-com-betslips-api-openapi.yml
  format: yaml
  label: MagicMarkets Betslips API
  slug: magicmarkets-com-betslips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmarkets-com/openapi/magicmarkets-com-betslips-api-openapi.yml
- filename: magicmarkets-com-heartbeats-api-openapi.yml
  format: yaml
  label: MagicMarkets Heartbeats API
  slug: magicmarkets-com-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmarkets-com/openapi/magicmarkets-com-heartbeats-api-openapi.yml
- filename: magicmarkets-com-market-data-api-openapi.yml
  format: yaml
  label: MagicMarkets Market data API
  slug: magicmarkets-com-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmarkets-com/openapi/magicmarkets-com-market-data-api-openapi.yml
- filename: magicmarkets-com-orders-api-openapi.yml
  format: yaml
  label: MagicMarkets Orders API
  slug: magicmarkets-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmarkets-com/openapi/magicmarkets-com-orders-api-openapi.yml
- filename: magicmarkets-com-reference-api-openapi.yml
  format: yaml
  label: MagicMarkets Reference API
  slug: magicmarkets-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmarkets-com/openapi/magicmarkets-com-reference-api-openapi.yml
- filename: magicmarkets-com-streaming-api-api-openapi.yml
  format: yaml
  label: MagicMarkets Streaming API
  slug: magicmarkets-com-streaming-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmarkets-com/openapi/magicmarkets-com-streaming-api-api-openapi.yml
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
  domain: magicmarkets.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 12:33:10 2027 GMT
  host: magicmarkets.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 01:23:27 2027 GMT
  host: docs.magicmarkets.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MagicMarkets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MagicMarkets, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MagicMarkets
provider_slug: magicmarkets-com
slug: magicmarkets-com-domain-security
source_filename: magicmarkets-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magicmarkets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:33:10 2027 GMT\n  hsts: false\n- host: docs.magicmarkets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:23:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: magicmarkets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magicmarkets-com/security/magicmarkets-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sports
- Prediction-Market
- Trading
- Finance
- Costa-Rica
---

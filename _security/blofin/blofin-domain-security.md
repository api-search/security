---
api_specs:
- filename: blofin-account-api-openapi.yml
  format: yaml
  label: BloFin Account API
  slug: blofin-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-account-api-openapi.yml
- filename: blofin-affiliate-api-openapi.yml
  format: yaml
  label: BloFin Affiliate API
  slug: blofin-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-affiliate-api-openapi.yml
- filename: blofin-asset-api-openapi.yml
  format: yaml
  label: BloFin Asset API
  slug: blofin-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-asset-api-openapi.yml
- filename: blofin-copytrading-api-openapi.yml
  format: yaml
  label: BloFin Copytrading API
  slug: blofin-copytrading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-copytrading-api-openapi.yml
- filename: blofin-market-api-openapi.yml
  format: yaml
  label: BloFin Market API
  slug: blofin-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-market-api-openapi.yml
- filename: blofin-oauth-api-openapi.yml
  format: yaml
  label: BloFin OAuth API
  slug: blofin-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-oauth-api-openapi.yml
- filename: blofin-spot-api-openapi.yml
  format: yaml
  label: BloFin Spot API
  slug: blofin-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-spot-api-openapi.yml
- filename: blofin-trade-api-openapi.yml
  format: yaml
  label: BloFin Trade API
  slug: blofin-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-trade-api-openapi.yml
- filename: blofin-user-api-openapi.yml
  format: yaml
  label: BloFin User API
  slug: blofin-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blofin/openapi/blofin-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blofin.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  8 11:29:37 2027 GMT
  host: blofin.com
  hsts: null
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
- cert_expires: Feb  8 11:29:37 2027 GMT
  host: docs.blofin.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  8 11:29:37 2027 GMT
  host: oauth.blofin.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BloFin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BloFin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BloFin
provider_slug: blofin
slug: blofin-domain-security
source_filename: blofin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blofin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:29:37 2027 GMT\n  hsts: null\n- host: docs.blofin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:29:37 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: oauth.blofin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:29:37 2027 GMT\n  hsts: null\ndomains:\n- domain: blofin.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0\
  \ issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blofin/security/blofin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Cryptocurrency Exchange
- Trading
- Futures
- Spot Trading
- Copy Trading
- WebSocket
---

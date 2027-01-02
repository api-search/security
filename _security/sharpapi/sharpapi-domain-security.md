---
api_specs:
- filename: sharpapi-account-api-openapi.yml
  format: yaml
  label: SharpAPI Account API
  slug: sharpapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-account-api-openapi.yml
- filename: sharpapi-betting-splits-api-openapi.yml
  format: yaml
  label: SharpAPI Betting Splits API
  slug: sharpapi-betting-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-betting-splits-api-openapi.yml
- filename: sharpapi-deep-links-api-openapi.yml
  format: yaml
  label: SharpAPI Deep Links API
  slug: sharpapi-deep-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-deep-links-api-openapi.yml
- filename: sharpapi-events-api-openapi.yml
  format: yaml
  label: SharpAPI Events API
  slug: sharpapi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-events-api-openapi.yml
- filename: sharpapi-futures-api-openapi.yml
  format: yaml
  label: SharpAPI Futures API
  slug: sharpapi-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-futures-api-openapi.yml
- filename: sharpapi-game-state-api-openapi.yml
  format: yaml
  label: SharpAPI Game State API
  slug: sharpapi-game-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-game-state-api-openapi.yml
- filename: sharpapi-health-api-openapi.yml
  format: yaml
  label: SharpAPI Health API
  slug: sharpapi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-health-api-openapi.yml
- filename: sharpapi-odds-api-openapi.yml
  format: yaml
  label: SharpAPI Odds API
  slug: sharpapi-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-odds-api-openapi.yml
- filename: sharpapi-opportunities-api-openapi.yml
  format: yaml
  label: SharpAPI Opportunities API
  slug: sharpapi-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-opportunities-api-openapi.yml
- filename: sharpapi-reference-data-api-openapi.yml
  format: yaml
  label: SharpAPI Reference Data API
  slug: sharpapi-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-reference-data-api-openapi.yml
- filename: sharpapi-streaming-api-openapi.yml
  format: yaml
  label: SharpAPI Streaming API
  slug: sharpapi-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharpapi/openapi/sharpapi-streaming-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sharpapi.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 00:06:56 2027 GMT
  host: sharpapi.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:43:41 2027 GMT
  host: docs.sharpapi.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 22:58:48 2027 GMT
  host: api.sharpapi.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SharpAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SharpAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SharpAPI
provider_slug: sharpapi
slug: sharpapi-domain-security
source_filename: sharpapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sharpapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 00:06:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sharpapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sharpapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:58:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sharpapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sharpapi/security/sharpapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports Betting
- Real-Time Data
- Gambling
---

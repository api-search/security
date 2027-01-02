---
api_specs:
- filename: gemini-trust-websocket-asyncapi.yml
  format: yaml
  label: Gemini WebSocket API
  slug: gemini-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/gemini-trust/asyncapi/gemini-trust-websocket-asyncapi.yml
- filename: gemini-trust-account-administration-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Account Administration API
  slug: gemini-trust-account-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-account-administration-api-openapi.yml
- filename: gemini-trust-clearing-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Clearing API
  slug: gemini-trust-clearing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-clearing-api-openapi.yml
- filename: gemini-trust-combos-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Combos API
  slug: gemini-trust-combos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-combos-api-openapi.yml
- filename: gemini-trust-derivatives-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Derivatives API
  slug: gemini-trust-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-derivatives-api-openapi.yml
- filename: gemini-trust-fund-management-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Fund Management API
  slug: gemini-trust-fund-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-fund-management-api-openapi.yml
- filename: gemini-trust-instant-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Instant API
  slug: gemini-trust-instant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-instant-api-openapi.yml
- filename: gemini-trust-margin-trading-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Margin Trading API
  slug: gemini-trust-margin-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-margin-trading-api-openapi.yml
- filename: gemini-trust-market-data-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Market Data API
  slug: gemini-trust-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-market-data-api-openapi.yml
- filename: gemini-trust-markets-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Markets API
  slug: gemini-trust-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-markets-api-openapi.yml
- filename: gemini-trust-oauth-api-openapi.yml
  format: yaml
  label: Gemini Trust Company OAuth API
  slug: gemini-trust-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-oauth-api-openapi.yml
- filename: gemini-trust-orders-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Orders API
  slug: gemini-trust-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-orders-api-openapi.yml
- filename: gemini-trust-positions-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Positions API
  slug: gemini-trust-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-positions-api-openapi.yml
- filename: gemini-trust-rewards-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Rewards API
  slug: gemini-trust-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-rewards-api-openapi.yml
- filename: gemini-trust-session-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Session API
  slug: gemini-trust-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-session-api-openapi.yml
- filename: gemini-trust-staking-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Staking API
  slug: gemini-trust-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-staking-api-openapi.yml
- filename: gemini-trust-terms-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Terms API
  slug: gemini-trust-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-terms-api-openapi.yml
- filename: gemini-trust-trading-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Trading API
  slug: gemini-trust-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-trading-api-openapi.yml
- filename: gemini-trust-volume-api-openapi.yml
  format: yaml
  label: Gemini Trust Company Volume API
  slug: gemini-trust-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemini-trust/openapi/gemini-trust-volume-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@gemini.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gemini.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Jun 23 17:16:12 2027 GMT
  host: www.gemini.com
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
- cert_expires: Jun 20 20:24:35 2027 GMT
  host: developer.gemini.com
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
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: ws.gemini.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gemini Trust Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gemini Trust Company, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gemini Trust Company
provider_slug: gemini-trust
slug: gemini-trust-domain-security
source_filename: gemini-trust-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gemini.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 17:16:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.gemini.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 20:24:35 2027 GMT\n  hsts: false\n- host: ws.gemini.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: gemini.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@gemini.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\
  \n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gemini-trust/security/gemini-trust-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Market Data
- Order Management
- Clearing
- Custody
- Financial Services
- Prediction Markets
- Staking
- Derivatives
- WebSocket
- FIX
- Real-Time
- A2A
---

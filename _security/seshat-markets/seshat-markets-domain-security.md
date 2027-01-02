---
api_specs:
- filename: seshat-markets-agent-api-openapi.yml
  format: yaml
  label: Seshat Markets Agent API
  slug: seshat-markets-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-agent-api-openapi.yml
- filename: seshat-markets-agent-intelligence-api-openapi.yml
  format: yaml
  label: Seshat Markets Agent Intelligence API
  slug: seshat-markets-agent-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-agent-intelligence-api-openapi.yml
- filename: seshat-markets-analysis-api-openapi.yml
  format: yaml
  label: Seshat Markets Analysis API
  slug: seshat-markets-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-analysis-api-openapi.yml
- filename: seshat-markets-discovery-api-openapi.yml
  format: yaml
  label: Seshat Markets Discovery API
  slug: seshat-markets-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-discovery-api-openapi.yml
- filename: seshat-markets-experimental-api-openapi.yml
  format: yaml
  label: Seshat Markets Experimental API
  slug: seshat-markets-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-experimental-api-openapi.yml
- filename: seshat-markets-forecast-api-openapi.yml
  format: yaml
  label: Seshat Markets Forecast API
  slug: seshat-markets-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-forecast-api-openapi.yml
- filename: seshat-markets-market-intelligence-api-openapi.yml
  format: yaml
  label: Seshat Markets Market Intelligence API
  slug: seshat-markets-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-market-intelligence-api-openapi.yml
- filename: seshat-markets-semantic-similarity-api-openapi.yml
  format: yaml
  label: Seshat Markets Semantic Similarity API
  slug: seshat-markets-semantic-similarity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-semantic-similarity-api-openapi.yml
- filename: seshat-markets-signal-api-openapi.yml
  format: yaml
  label: Seshat Markets Signal API
  slug: seshat-markets-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-signal-api-openapi.yml
- filename: seshat-markets-verification-api-openapi.yml
  format: yaml
  label: Seshat Markets Verification API
  slug: seshat-markets-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:admin@seshat.markets"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: seshat.markets
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 31 10:22:14 2027 GMT
  host: seshat.markets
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
- cert_expires: Jan 31 10:22:14 2027 GMT
  host: kronos.seshat.markets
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Seshat Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seshat Markets, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Seshat Markets
provider_slug: seshat-markets
slug: seshat-markets-domain-security
source_filename: seshat-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seshat.markets\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:22:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kronos.seshat.markets\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:22:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: seshat.markets\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:admin@seshat.markets\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seshat-markets/security/seshat-markets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Fintech
- Cryptocurrency
- Commodities
- Forecasting
- Predictions
- Market Data
- Trading Signals
- Research
- AI Agents
- MCP
- A2A
- x402
- llms.txt
- Agent Skills
---

---
api_specs:
- filename: capital-com-public-api-asyncapi.yml
  format: yaml
  label: Capital.com WebSocket API
  slug: capital-com-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/capital-com-public-api/asyncapi/capital-com-public-api-asyncapi.yml
- filename: capital-com-public-api-accounts-api-openapi.yml
  format: yaml
  label: Capital.com Public API Accounts API
  slug: capital-com-public-api-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-com-public-api/openapi/capital-com-public-api-accounts-api-openapi.yml
- filename: capital-com-public-api-general-api-openapi.yml
  format: yaml
  label: Capital.com Public API General API
  slug: capital-com-public-api-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-com-public-api/openapi/capital-com-public-api-general-api-openapi.yml
- filename: capital-com-public-api-history-api-openapi.yml
  format: yaml
  label: Capital.com Public API History API
  slug: capital-com-public-api-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-com-public-api/openapi/capital-com-public-api-history-api-openapi.yml
- filename: capital-com-public-api-markets-api-openapi.yml
  format: yaml
  label: Capital.com Public API Markets API
  slug: capital-com-public-api-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-com-public-api/openapi/capital-com-public-api-markets-api-openapi.yml
- filename: capital-com-public-api-positions-api-openapi.yml
  format: yaml
  label: Capital.com Public API Positions API
  slug: capital-com-public-api-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-com-public-api/openapi/capital-com-public-api-positions-api-openapi.yml
- filename: capital-com-public-api-session-api-openapi.yml
  format: yaml
  label: Capital.com Public API Session API
  slug: capital-com-public-api-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-com-public-api/openapi/capital-com-public-api-session-api-openapi.yml
- filename: capital-com-public-api-working-orders-api-openapi.yml
  format: yaml
  label: Capital.com Public API Working Orders API
  slug: capital-com-public-api-working-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-com-public-api/openapi/capital-com-public-api-working-orders-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: true
  domain: capital.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: backend-capital.com
  spf: false
hosts:
- cert_expires: Jan 25 23:59:59 2027 GMT
  host: capital.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:30:48 2027 GMT
  host: open-api.capital.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 22 05:26:40 2027 GMT
  host: api-capital.backend-capital.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Capital.com Public API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capital.com Public API, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Capital.com Public API
provider_slug: capital-com-public-api
slug: capital-com-public-api-domain-security
source_filename: capital-com-public-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capital.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open-api.capital.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:30:48 2027 GMT\n  hsts: false\n- host: api-capital.backend-capital.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 05:26:40 2027 GMT\n  hsts: null\ndomains:\n- domain: capital.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: backend-capital.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capital-com-public-api/security/capital-com-public-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CFD
- Commodities
- Cryptocurrency
- Finance
- Foreign Exchange
- Indices
- Market Data
- Share
- Streaming
- Trading
- WebSocket
- Real-Time
---

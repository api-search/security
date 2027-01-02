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
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: capital.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - notion
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: backend-capital.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: Jan 25 23:59:59 2027 GMT
  host: capital.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:30:48 2027 GMT
  host: open-api.capital.com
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
- cert_expires: Jan 22 05:26:40 2027 GMT
  host: api-capital.backend-capital.com
  hsts: null
  https: true
  https_record:
    present: false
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
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open-api.capital.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:30:48 2027 GMT\n  hsts: false\n- host: api-capital.backend-capital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 05:26:40 2027 GMT\n  hsts: null\ndomains:\n- domain: capital.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue\
  \ \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: backend-capital.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - globalsign\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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

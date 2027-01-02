---
api_specs:
- filename: eventedge-oracle-cancellation-api-openapi.yml
  format: yaml
  label: EventEdge Oracle Cancellation API
  slug: eventedge-oracle-cancellation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventedge-oracle/openapi/eventedge-oracle-cancellation-api-openapi.yml
- filename: eventedge-oracle-one-time-payments-api-openapi.yml
  format: yaml
  label: EventEdge Oracle One-time payments API
  slug: eventedge-oracle-one-time-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventedge-oracle/openapi/eventedge-oracle-one-time-payments-api-openapi.yml
- filename: eventedge-oracle-recurring-payments-api-openapi.yml
  format: yaml
  label: EventEdge Oracle Recurring payments API
  slug: eventedge-oracle-recurring-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventedge-oracle/openapi/eventedge-oracle-recurring-payments-api-openapi.yml
- filename: eventedge-oracle-refunds-api-openapi.yml
  format: yaml
  label: EventEdge Oracle Refunds API
  slug: eventedge-oracle-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventedge-oracle/openapi/eventedge-oracle-refunds-api-openapi.yml
- filename: eventedge-oracle-service-api-openapi.yml
  format: yaml
  label: EventEdge Oracle Service API
  slug: eventedge-oracle-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventedge-oracle/openapi/eventedge-oracle-service-api-openapi.yml
- filename: eventedge-oracle-subscriptions-api-openapi.yml
  format: yaml
  label: EventEdge Oracle Subscriptions API
  slug: eventedge-oracle-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventedge-oracle/openapi/eventedge-oracle-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arakelproof.space
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:legal@p2flux.com"
  - 0 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: p2flux.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 11:57:21 2027 GMT
  host: edge.arakelproof.space
  hsts: null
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
- cert_expires: Jan 17 22:05:38 2027 GMT
  host: api.p2flux.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 06:47:35 2027 GMT
  host: api-test.p2flux.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EventEdge Oracle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EventEdge Oracle, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: EventEdge Oracle
provider_slug: eventedge-oracle
slug: eventedge-oracle-domain-security
source_filename: eventedge-oracle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edge.arakelproof.space\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:57:21 2027 GMT\n  hsts: null\n- host: api.p2flux.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:05:38 2027 GMT\n  hsts: null\n- host: api-test.p2flux.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 06:47:35 2027 GMT\n  hsts: null\ndomains:\n- domain: arakelproof.space\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: p2flux.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:legal@p2flux.com\"\n  - 0 issuewild \";\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eventedge-oracle/security/eventedge-oracle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Prediction Markets
- x402
- AI Agents
- Polymarket
- Kalshi
- Market Context
- Decision Support
- Finance
- A2A
---

---
api_specs:
- filename: truelayer-mandates-api-openapi.yml
  format: yaml
  label: TrueLayer Mandates API
  slug: truelayer-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelayer/openapi/truelayer-mandates-api-openapi.yml
- filename: truelayer-merchant-accounts-api-openapi.yml
  format: yaml
  label: TrueLayer Merchant Accounts API
  slug: truelayer-merchant-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelayer/openapi/truelayer-merchant-accounts-api-openapi.yml
- filename: truelayer-payments-api-openapi.yml
  format: yaml
  label: TrueLayer Payments API
  slug: truelayer-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelayer/openapi/truelayer-payments-api-openapi.yml
- filename: truelayer-payouts-api-openapi.yml
  format: yaml
  label: TrueLayer Payouts API
  slug: truelayer-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelayer/openapi/truelayer-payouts-api-openapi.yml
- filename: truelayer-refunds-api-openapi.yml
  format: yaml
  label: TrueLayer Refunds API
  slug: truelayer-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelayer/openapi/truelayer-refunds-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: truelayer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - dropbox
  - google
  - microsoft
  - miro
  - notion
  - slack
hosts:
- cert_expires: Feb 10 16:03:50 2027 GMT
  host: truelayer.com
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
- cert_expires: Jan 30 01:50:05 2027 GMT
  host: docs.truelayer.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  9 20:02:17 2027 GMT
  host: api.truelayer.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: TrueLayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrueLayer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TrueLayer
provider_slug: truelayer
slug: truelayer-domain-security
source_filename: truelayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truelayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 16:03:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.truelayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:50:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.truelayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:02:17 2027 GMT\n  hsts: null\ndomains:\n- domain: truelayer.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truelayer/security/truelayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data API
- Financial Services
- Open Banking
- Payments
- PSD2
- UK Banking
- VRP
---

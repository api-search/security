---
api_specs:
- filename: ledger-investing-cashflow-models-api-openapi.yml
  format: yaml
  label: Ledger Investing Cashflow Models API
  slug: ledger-investing-cashflow-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledger-investing/openapi/ledger-investing-cashflow-models-api-openapi.yml
- filename: ledger-investing-development-models-api-openapi.yml
  format: yaml
  label: Ledger Investing Development Models API
  slug: ledger-investing-development-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledger-investing/openapi/ledger-investing-development-models-api-openapi.yml
- filename: ledger-investing-forecast-models-api-openapi.yml
  format: yaml
  label: Ledger Investing Forecast Models API
  slug: ledger-investing-forecast-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledger-investing/openapi/ledger-investing-forecast-models-api-openapi.yml
- filename: ledger-investing-tail-models-api-openapi.yml
  format: yaml
  label: Ledger Investing Tail Models API
  slug: ledger-investing-tail-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledger-investing/openapi/ledger-investing-tail-models-api-openapi.yml
- filename: ledger-investing-tasks-api-openapi.yml
  format: yaml
  label: Ledger Investing Tasks API
  slug: ledger-investing-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledger-investing/openapi/ledger-investing-tasks-api-openapi.yml
- filename: ledger-investing-triangles-api-openapi.yml
  format: yaml
  label: Ledger Investing Triangles API
  slug: ledger-investing-triangles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledger-investing/openapi/ledger-investing-triangles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ledgerinvesting.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - dropbox
  - microsoft
  - notion
  - slack
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs-hosted.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 21:38:30 2027 GMT
  host: www.ledgerinvesting.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 04:09:04 2027 GMT
  host: ledger-investing-ledger-analytics.readthedocs-hosted.com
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
- cert_expires: Jan 16 19:11:08 2027 GMT
  host: api.korra.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ledger Investing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ledger Investing, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ledger Investing
provider_slug: ledger-investing
slug: ledger-investing-domain-security
source_filename: ledger-investing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ledgerinvesting.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:38:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: ledger-investing-ledger-analytics.readthedocs-hosted.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:09:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.korra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 19:11:08 2027 GMT\n  hsts: null\ndomains:\n- domain: ledgerinvesting.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"\
  letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - dropbox\n  - microsoft\n  - notion\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs-hosted.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ledger-investing/security/ledger-investing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance Tech
- Insurance
- Reinsurance
- Insurance-Linked Securities
- Actuarial
- Analytics
- Capital Markets
- Data Science
- Financial Services
---

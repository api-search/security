---
api_specs:
- filename: galileo-fs-config-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies Config API
  slug: galileo-fs-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-config-api-openapi.yml
- filename: galileo-fs-dispute-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies Dispute API
  slug: galileo-fs-dispute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-dispute-api-openapi.yml
- filename: galileo-fs-events-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies Events API
  slug: galileo-fs-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-events-api-openapi.yml
- filename: galileo-fs-externaltransactions-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies ExternalTransactions API
  slug: galileo-fs-externaltransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-externaltransactions-api-openapi.yml
- filename: galileo-fs-loan-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies Loan API
  slug: galileo-fs-loan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-loan-api-openapi.yml
- filename: galileo-fs-paymenthub-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies PaymentHub API
  slug: galileo-fs-paymenthub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-paymenthub-api-openapi.yml
- filename: galileo-fs-program-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies Program API
  slug: galileo-fs-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-program-api-openapi.yml
- filename: galileo-fs-risk-api-openapi.yml
  format: yaml
  label: Galileo Financial Technologies Risk API
  slug: galileo-fs-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galileo-fs/openapi/galileo-fs-risk-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "godaddy.com"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sofi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: galileo-ft.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - openai
  - postman
hosts:
- cert_expires: Feb  3 23:04:13 2027 GMT
  host: tech.sofi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 04:30:51 2027 GMT
  host: docs.galileo-ft.com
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
- cert_expires: Feb 14 01:45:01 2027 GMT
  host: api-sandbox.cv.gpsrv.com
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
name: Galileo Financial Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Galileo Financial Technologies, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Galileo Financial Technologies
provider_slug: galileo-fs
slug: galileo-fs-domain-security
source_filename: galileo-fs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tech.sofi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:04:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.galileo-ft.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 04:30:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-sandbox.cv.gpsrv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:45:01 2027 GMT\n  hsts: null\ndomains:\n- domain: sofi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"globalsign.com\"\n \
  \ - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: galileo-ft.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/galileo-fs/security/galileo-fs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Banking as a Service
- Card Issuing
- Banking
- Payments
- ACH
---

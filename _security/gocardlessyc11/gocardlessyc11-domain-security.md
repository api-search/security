---
api_specs:
- filename: gocardlessyc11-api-reference-openapi-generated.yml
  format: yaml
  label: GoCardless API Reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardlessyc11/openapi/_ae-authored/gocardlessyc11-api-reference-openapi-generated.yml
- filename: gocardlessyc11-bank-account-data-openapi-generated.yml
  format: yaml
  label: GoCardless Overview API
  slug: bank-account-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardlessyc11/openapi/_ae-authored/gocardlessyc11-bank-account-data-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:core-infrastructure-ext@gocardless.com"
  - 0 issue "actalis.it"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gocardless.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - postman
  - twilio
hosts:
- cert_expires: Feb 20 18:38:59 2027 GMT
  host: gocardless.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 07:42:32 2027 GMT
  host: docs.gocardless.com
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
- cert_expires: Feb 19 05:05:52 2027 GMT
  host: api.gocardless.com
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
name: GoCardless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoCardless, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GoCardless
provider_slug: gocardlessyc11
slug: gocardlessyc11-domain-security
source_filename: gocardlessyc11-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gocardless.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:38:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: docs.gocardless.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:42:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gocardless.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:05:52 2027 GMT\n  hsts: null\ndomains:\n- domain: gocardless.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:core-infrastructure-ext@gocardless.com\"\
  \n  - 0 issue \"actalis.it\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - postman\n  - twilio\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gocardlessyc11/security/gocardlessyc11-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Direct Debit
- Recurring Payments
---

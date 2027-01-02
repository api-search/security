---
api_specs:
- filename: nextpay-core-openapi-generated.yml
  format: yaml
  label: NextPay core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextpay/openapi/_ae-authored/nextpay-core-openapi-generated.yml
- filename: nextpay-tutorials-openapi-generated.yml
  format: yaml
  label: NextPay tutorials API
  slug: tutorials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextpay/openapi/_ae-authored/nextpay-tutorials-openapi-generated.yml
- filename: nextpay-use-cases-openapi-generated.yml
  format: yaml
  label: NextPay use cases API
  slug: use-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextpay/openapi/_ae-authored/nextpay-use-cases-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nextpay.ph
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 10:45:21 2027 GMT
  host: nextpay.ph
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NextPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NextPay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NextPay
provider_slug: nextpay
slug: nextpay-domain-security
source_filename: nextpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nextpay.ph\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:45:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nextpay.ph\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextpay/security/nextpay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payroll
- Invoicing
- Collection
- Dashboards
- Philippines
---

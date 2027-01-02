---
api_specs:
- filename: intuit-customers-api-openapi.yml
  format: yaml
  label: Intuit Customers API
  slug: intuit-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intuit/openapi/intuit-customers-api-openapi.yml
- filename: intuit-invoices-api-openapi.yml
  format: yaml
  label: Intuit Invoices API
  slug: intuit-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intuit/openapi/intuit-invoices-api-openapi.yml
- filename: intuit-items-api-openapi.yml
  format: yaml
  label: Intuit Items API
  slug: intuit-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intuit/openapi/intuit-items-api-openapi.yml
- filename: intuit-payments-api-openapi.yml
  format: yaml
  label: Intuit Payments API
  slug: intuit-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intuit/openapi/intuit-payments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issue "globalsign.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: intuit.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - notion
  - slack
  - stripe
hosts:
- cert_expires: May  9 23:59:59 2027 GMT
  host: www.intuit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: developer.intuit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 29 23:59:59 2027 GMT
  host: api.intuit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Intuit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intuit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Intuit
provider_slug: intuit
slug: intuit-domain-security
source_filename: intuit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.intuit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: null\n- host: developer.intuit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\n- host: api.intuit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: intuit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n\
  \  - microsoft\n  - notion\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intuit/security/intuit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Accounting
- Custom Fields
- Finance
- Financial Services
- Invoicing
- Payments
- Payroll
- Project Management
- Sales Tax
- Small Business
- Tax
- Tax Preparation
- Time Tracking
- Fortune 1000
---

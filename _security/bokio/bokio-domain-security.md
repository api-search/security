---
api_specs:
- filename: bokio-authorization-api-openapi.yml
  format: yaml
  label: Bokio Authorization API
  slug: bokio-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-authorization-api-openapi.yml
- filename: bokio-bank-payments-api-openapi.yml
  format: yaml
  label: Bokio Bank Payments API
  slug: bokio-bank-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-bank-payments-api-openapi.yml
- filename: bokio-chart-of-accounts-api-openapi.yml
  format: yaml
  label: Bokio Chart Of Accounts API
  slug: bokio-chart-of-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-chart-of-accounts-api-openapi.yml
- filename: bokio-company-information-api-openapi.yml
  format: yaml
  label: Bokio Company Information API
  slug: bokio-company-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-company-information-api-openapi.yml
- filename: bokio-connections-api-openapi.yml
  format: yaml
  label: Bokio Connections API
  slug: bokio-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-connections-api-openapi.yml
- filename: bokio-credit-notes-api-openapi.yml
  format: yaml
  label: Bokio Credit Notes API
  slug: bokio-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-credit-notes-api-openapi.yml
- filename: bokio-customers-api-openapi.yml
  format: yaml
  label: Bokio Customers API
  slug: bokio-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-customers-api-openapi.yml
- filename: bokio-fiscal-years-api-openapi.yml
  format: yaml
  label: Bokio Fiscal Years API
  slug: bokio-fiscal-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-fiscal-years-api-openapi.yml
- filename: bokio-invoices-api-openapi.yml
  format: yaml
  label: Bokio Invoices API
  slug: bokio-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-invoices-api-openapi.yml
- filename: bokio-items-api-openapi.yml
  format: yaml
  label: Bokio Items API
  slug: bokio-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-items-api-openapi.yml
- filename: bokio-journal-entries-api-openapi.yml
  format: yaml
  label: Bokio Journal Entries API
  slug: bokio-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-journal-entries-api-openapi.yml
- filename: bokio-sie-files-api-openapi.yml
  format: yaml
  label: Bokio Sie Files API
  slug: bokio-sie-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-sie-files-api-openapi.yml
- filename: bokio-supplier-invoices-api-openapi.yml
  format: yaml
  label: Bokio Supplier Invoices API
  slug: bokio-supplier-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-supplier-invoices-api-openapi.yml
- filename: bokio-suppliers-api-openapi.yml
  format: yaml
  label: Bokio Suppliers API
  slug: bokio-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-suppliers-api-openapi.yml
- filename: bokio-tag-groups-api-openapi.yml
  format: yaml
  label: Bokio Tag Groups API
  slug: bokio-tag-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-tag-groups-api-openapi.yml
- filename: bokio-uploads-api-openapi.yml
  format: yaml
  label: Bokio Uploads API
  slug: bokio-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "godaddy.com"
  - 0 iodef "mailto:security@bokio.se"
  - 0 issue "certainly.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bokio.se
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 30 15:41:10 2027 GMT
  host: bokio.se
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 19:55:13 2027 GMT
  host: docs.bokio.se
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
- cert_expires: May 30 23:59:59 2027 GMT
  host: api.bokio.se
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bokio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bokio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bokio
provider_slug: bokio
slug: bokio-domain-security
source_filename: bokio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bokio.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 15:41:10 2027 GMT\n  hsts: false\n- host: docs.bokio.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 19:55:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bokio.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bokio.se\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 iodef \"mailto:security@bokio.se\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bokio/security/bokio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Accounting
- Bookkeeping
- Invoicing
- Payments
- Sweden
- Small Business
- OAuth
- Authentication
---

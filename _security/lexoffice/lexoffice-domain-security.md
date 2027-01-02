---
api_specs:
- filename: lexoffice-contacts-api-openapi.yml
  format: yaml
  label: lexoffice Contacts API
  slug: lexoffice-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-contacts-api-openapi.yml
- filename: lexoffice-credit-notes-api-openapi.yml
  format: yaml
  label: lexoffice Credit Notes API
  slug: lexoffice-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-credit-notes-api-openapi.yml
- filename: lexoffice-delivery-notes-api-openapi.yml
  format: yaml
  label: lexoffice Delivery Notes API
  slug: lexoffice-delivery-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-delivery-notes-api-openapi.yml
- filename: lexoffice-down-payment-invoices-api-openapi.yml
  format: yaml
  label: lexoffice Down Payment Invoices API
  slug: lexoffice-down-payment-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-down-payment-invoices-api-openapi.yml
- filename: lexoffice-dunnings-api-openapi.yml
  format: yaml
  label: lexoffice Dunnings API
  slug: lexoffice-dunnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-dunnings-api-openapi.yml
- filename: lexoffice-event-subscriptions-api-openapi.yml
  format: yaml
  label: lexoffice Event Subscriptions API
  slug: lexoffice-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-event-subscriptions-api-openapi.yml
- filename: lexoffice-files-api-openapi.yml
  format: yaml
  label: lexoffice Files API
  slug: lexoffice-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-files-api-openapi.yml
- filename: lexoffice-invoices-api-openapi.yml
  format: yaml
  label: lexoffice Invoices API
  slug: lexoffice-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-invoices-api-openapi.yml
- filename: lexoffice-order-confirmations-api-openapi.yml
  format: yaml
  label: lexoffice Order Confirmations API
  slug: lexoffice-order-confirmations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-order-confirmations-api-openapi.yml
- filename: lexoffice-payments-api-openapi.yml
  format: yaml
  label: lexoffice Payments API
  slug: lexoffice-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-payments-api-openapi.yml
- filename: lexoffice-profile-api-openapi.yml
  format: yaml
  label: lexoffice Profile API
  slug: lexoffice-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-profile-api-openapi.yml
- filename: lexoffice-quotations-api-openapi.yml
  format: yaml
  label: lexoffice Quotations API
  slug: lexoffice-quotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-quotations-api-openapi.yml
- filename: lexoffice-recurring-templates-api-openapi.yml
  format: yaml
  label: lexoffice Recurring Templates API
  slug: lexoffice-recurring-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-recurring-templates-api-openapi.yml
- filename: lexoffice-vouchers-api-openapi.yml
  format: yaml
  label: lexoffice Vouchers API
  slug: lexoffice-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexoffice/openapi/lexoffice-vouchers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lexware.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - miro
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lexware.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: www.lexware.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: developers.lexware.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: api.lexware.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: lexoffice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lexoffice, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: lexoffice
provider_slug: lexoffice
slug: lexoffice-domain-security
source_filename: lexoffice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lexware.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: false\n- host: developers.lexware.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: false\n- host: api.lexware.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: lexware.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lexware.io\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lexoffice/security/lexoffice-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Accounting
- Invoicing
- Bookkeeping
- Finance
- Germany
- Vouchers
- Contacts
- Software-as-a-Service
- Financial Software
---

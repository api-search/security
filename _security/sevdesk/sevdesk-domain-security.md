---
api_specs:
- filename: sevdesk-checkaccount-api-openapi.yml
  format: yaml
  label: sevdesk CheckAccount API
  slug: sevdesk-checkaccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-checkaccount-api-openapi.yml
- filename: sevdesk-checkaccounttransaction-api-openapi.yml
  format: yaml
  label: sevdesk CheckAccountTransaction API
  slug: sevdesk-checkaccounttransaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-checkaccounttransaction-api-openapi.yml
- filename: sevdesk-contact-api-openapi.yml
  format: yaml
  label: sevdesk Contact API
  slug: sevdesk-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-contact-api-openapi.yml
- filename: sevdesk-invoice-api-openapi.yml
  format: yaml
  label: sevdesk Invoice API
  slug: sevdesk-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-invoice-api-openapi.yml
- filename: sevdesk-order-api-openapi.yml
  format: yaml
  label: sevdesk Order API
  slug: sevdesk-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-order-api-openapi.yml
- filename: sevdesk-part-api-openapi.yml
  format: yaml
  label: sevdesk Part API
  slug: sevdesk-part-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-part-api-openapi.yml
- filename: sevdesk-tag-api-openapi.yml
  format: yaml
  label: sevdesk Tag API
  slug: sevdesk-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-tag-api-openapi.yml
- filename: sevdesk-voucher-api-openapi.yml
  format: yaml
  label: sevdesk Voucher API
  slug: sevdesk-voucher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-voucher-api-openapi.yml
- filename: sevdesk-credit-note-api-openapi.yml
  format: yaml
  label: sevdesk Credit Note API
  slug: sevdesk-credit-note-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevdesk/openapi/sevdesk-credit-note-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sevdesk.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 02:50:01 2027 GMT
  host: sevdesk.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 03:53:53 2027 GMT
  host: api.sevdesk.de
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
- cert_expires: Jan 30 03:53:53 2027 GMT
  host: my.sevdesk.de
  hsts: true
  hsts_max_age: 63072000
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
name: sevdesk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sevdesk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: sevdesk
provider_slug: sevdesk
slug: sevdesk-domain-security
source_filename: sevdesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sevdesk.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 02:50:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sevdesk.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:53:53 2027 GMT\n  hsts: false\n- host: my.sevdesk.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:53:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sevdesk.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sevdesk/security/sevdesk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Invoicing
- Bookkeeping
- Finance
- Germany
- Vouchers
- Contacts
- Software-as-a-Service
- ERP
- Financial Software
---

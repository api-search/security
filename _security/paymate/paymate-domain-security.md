---
api_specs:
- filename: paymate-businesses-api-openapi.yml
  format: yaml
  label: PayMate Businesses API
  slug: paymate-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-businesses-api-openapi.yml
- filename: paymate-cards-api-openapi.yml
  format: yaml
  label: PayMate Cards API
  slug: paymate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-cards-api-openapi.yml
- filename: paymate-collections-api-openapi.yml
  format: yaml
  label: PayMate Collections API
  slug: paymate-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-collections-api-openapi.yml
- filename: paymate-contacts-api-openapi.yml
  format: yaml
  label: PayMate Contacts API
  slug: paymate-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-contacts-api-openapi.yml
- filename: paymate-payments-api-openapi.yml
  format: yaml
  label: PayMate Payments API
  slug: paymate-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-payments-api-openapi.yml
- filename: paymate-reference-api-openapi.yml
  format: yaml
  label: PayMate Reference API
  slug: paymate-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paymate.in
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paymate.co.in
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May  7 12:22:58 2027 GMT
  host: paymate.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: uat.paymate.co.in
  https: false
  https_record:
    present: false
- cert_expires: May 13 09:47:03 2027 GMT
  host: api.paymate.my
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PayMate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayMate, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PayMate
provider_slug: paymate
slug: paymate-domain-security
source_filename: paymate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paymate.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  7 12:22:58 2027 GMT\n  hsts: null\n- host: uat.paymate.co.in\n  https_record:\n    present: false\n  https: false\n- host: api.paymate.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 09:47:03 2027 GMT\n  hsts: null\ndomains:\n- domain: paymate.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: paymate.co.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paymate/security/paymate-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Payments
- B2B Payments
- Accounts Payable
- Accounts Receivable
- Supply Chain Finance
- Invoice Discounting
- Working Capital
- Commercial Cards
- Financial Services
- India
- Fintech
- Company
---

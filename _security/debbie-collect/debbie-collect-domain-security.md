---
api_specs:
- filename: debbie-collect-billing-api-openapi.yml
  format: yaml
  label: Debbie Collect Billing API
  slug: debbie-collect-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-billing-api-openapi.yml
- filename: debbie-collect-case-vouchers-api-openapi.yml
  format: yaml
  label: Debbie Collect Case Vouchers API
  slug: debbie-collect-case-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-case-vouchers-api-openapi.yml
- filename: debbie-collect-cases-api-openapi.yml
  format: yaml
  label: Debbie Collect Cases API
  slug: debbie-collect-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-cases-api-openapi.yml
- filename: debbie-collect-creditors-api-openapi.yml
  format: yaml
  label: Debbie Collect Creditors API
  slug: debbie-collect-creditors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-creditors-api-openapi.yml
- filename: debbie-collect-customers-api-openapi.yml
  format: yaml
  label: Debbie Collect Customers API
  slug: debbie-collect-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-customers-api-openapi.yml
- filename: debbie-collect-files-api-openapi.yml
  format: yaml
  label: Debbie Collect Files API
  slug: debbie-collect-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-files-api-openapi.yml
- filename: debbie-collect-payments-api-openapi.yml
  format: yaml
  label: Debbie Collect Payments API
  slug: debbie-collect-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-payments-api-openapi.yml
- filename: debbie-collect-properties-api-openapi.yml
  format: yaml
  label: Debbie Collect Properties API
  slug: debbie-collect-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-properties-api-openapi.yml
- filename: debbie-collect-updates-api-openapi.yml
  format: yaml
  label: Debbie Collect Updates API
  slug: debbie-collect-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-updates-api-openapi.yml
- filename: debbie-collect-webhooks-api-openapi.yml
  format: yaml
  label: Debbie Collect Webhooks API
  slug: debbie-collect-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debbie-collect/openapi/debbie-collect-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: debbiecollect.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: debbie.dk
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 18:03:39 2027 GMT
  host: debbiecollect.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 20:12:06 2027 GMT
  host: documentation.debbiecollect.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.debbie.dk
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Debbie Collect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Debbie Collect, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Debbie Collect
provider_slug: debbie-collect
slug: debbie-collect-domain-security
source_filename: debbie-collect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: debbiecollect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 18:03:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: documentation.debbiecollect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:12:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.debbie.dk\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: debbiecollect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: debbie.dk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/debbie-collect/security/debbie-collect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounts Receivable
- Collection
- Debt Collection
- Fintech
- Payments
- Software-as-a-Service
---

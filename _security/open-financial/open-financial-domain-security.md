---
api_specs:
- filename: open-financial-accounts-api-openapi.yml
  format: yaml
  label: Open (open.money) Accounts API
  slug: open-financial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-accounts-api-openapi.yml
- filename: open-financial-constants-api-openapi.yml
  format: yaml
  label: Open (open.money) Constants API
  slug: open-financial-constants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-constants-api-openapi.yml
- filename: open-financial-events-api-openapi.yml
  format: yaml
  label: Open (open.money) Events API
  slug: open-financial-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-events-api-openapi.yml
- filename: open-financial-icp-api-openapi.yml
  format: yaml
  label: Open (open.money) Icp API
  slug: open-financial-icp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-icp-api-openapi.yml
- filename: open-financial-kycs-api-openapi.yml
  format: yaml
  label: Open (open.money) Kycs API
  slug: open-financial-kycs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-kycs-api-openapi.yml
- filename: open-financial-pg-api-openapi.yml
  format: yaml
  label: Open (open.money) Pg API
  slug: open-financial-pg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-pg-api-openapi.yml
- filename: open-financial-pg-settlements-api-openapi.yml
  format: yaml
  label: Open (open.money) Pg Settlements API
  slug: open-financial-pg-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-pg-settlements-api-openapi.yml
- filename: open-financial-refund-api-openapi.yml
  format: yaml
  label: Open (open.money) Refund API
  slug: open-financial-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-refund-api-openapi.yml
- filename: open-financial-transfers-api-openapi.yml
  format: yaml
  label: Open (open.money) Transfers API
  slug: open-financial-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-transfers-api-openapi.yml
- filename: open-financial-verifications-api-openapi.yml
  format: yaml
  label: Open (open.money) Verifications API
  slug: open-financial-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-financial/openapi/open-financial-verifications-api-openapi.yml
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
  domain: open.money
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zwitch.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 21:18:43 2027 GMT
  host: open.money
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
- cert_expires: May  8 17:00:53 2027 GMT
  host: www.zwitch.io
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
- host: developers.zwitch.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Open (open.money) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open (open.money), probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Open (open.money)
provider_slug: open-financial
slug: open-financial-domain-security
source_filename: open-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: open.money\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:18:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.zwitch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 17:00:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.zwitch.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: open.money\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: zwitch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-financial/security/open-financial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Connected Banking
- Neobank
- Small Business
- Embedded Finance
- Banking as a Service
- Payments
- Payouts
- UPI
- Accounting
- Payroll
- Expense Management
- India
- Fintech
---

---
api_specs:
- filename: numeral-customers-api-openapi.yml
  format: yaml
  label: Numeral Customers API
  slug: numeral-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numeral/openapi/numeral-customers-api-openapi.yml
- filename: numeral-health-api-openapi.yml
  format: yaml
  label: Numeral Health API
  slug: numeral-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numeral/openapi/numeral-health-api-openapi.yml
- filename: numeral-products-api-openapi.yml
  format: yaml
  label: Numeral Products API
  slug: numeral-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numeral/openapi/numeral-products-api-openapi.yml
- filename: numeral-refunds-api-openapi.yml
  format: yaml
  label: Numeral Refunds API
  slug: numeral-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numeral/openapi/numeral-refunds-api-openapi.yml
- filename: numeral-tax-calculations-api-openapi.yml
  format: yaml
  label: Numeral Tax Calculations API
  slug: numeral-tax-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numeral/openapi/numeral-tax-calculations-api-openapi.yml
- filename: numeral-transactions-api-openapi.yml
  format: yaml
  label: Numeral Transactions API
  slug: numeral-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numeral/openapi/numeral-transactions-api-openapi.yml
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
  domain: numeral.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: numeralhq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Jan 21 23:35:53 2027 GMT
  host: www.numeral.com
  hsts: false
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
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: api.numeralhq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 08:08:07 2027 GMT
  host: docs.numeral.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Numeral Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Numeral, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Numeral
provider_slug: numeral
slug: numeral-domain-security
source_filename: numeral-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.numeral.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:35:53 2027 GMT\n  hsts: false\n- host: api.numeralhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: false\n- host: docs.numeral.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:08:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: numeral.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: numeralhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/numeral/security/numeral-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Tax
- Tax Compliance
- Tax Calculation
- E-Commerce
- Software-as-a-Service
- Tax
---

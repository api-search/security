---
api_specs:
- filename: skimbit-commissions-api-openapi.yml
  format: yaml
  label: SkimBit Commissions API
  slug: skimbit-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-commissions-api-openapi.yml
- filename: skimbit-domains-api-openapi.yml
  format: yaml
  label: SkimBit Domains API
  slug: skimbit-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-domains-api-openapi.yml
- filename: skimbit-merchants-api-openapi.yml
  format: yaml
  label: SkimBit Merchants API
  slug: skimbit-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-merchants-api-openapi.yml
- filename: skimbit-offers-api-openapi.yml
  format: yaml
  label: SkimBit Offers API
  slug: skimbit-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-offers-api-openapi.yml
- filename: skimbit-payments-api-openapi.yml
  format: yaml
  label: SkimBit Payments API
  slug: skimbit-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-payments-api-openapi.yml
- filename: skimbit-products-api-openapi.yml
  format: yaml
  label: SkimBit Products API
  slug: skimbit-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-products-api-openapi.yml
- filename: skimbit-reports-api-openapi.yml
  format: yaml
  label: SkimBit Reports API
  slug: skimbit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-reports-api-openapi.yml
- filename: skimbit-verticals-api-openapi.yml
  format: yaml
  label: SkimBit Verticals API
  slug: skimbit-verticals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimbit/openapi/skimbit-verticals-api-openapi.yml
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
  domain: skimlinks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skimapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jul  2 23:59:59 2027 GMT
  host: skimlinks.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 22:16:36 2027 GMT
  host: developers.skimlinks.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 04:49:13 2027 GMT
  host: reporting.skimapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SkimBit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SkimBit, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SkimBit
provider_slug: skimbit
slug: skimbit-domain-security
source_filename: skimbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skimlinks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developers.skimlinks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:16:36 2027 GMT\n  hsts: false\n- host: reporting.skimapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 04:49:13 2027 GMT\n  hsts: null\ndomains:\n- domain: skimlinks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: skimapis.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skimbit/security/skimbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Affiliate Marketing
- Content Monetization
- Commerce
- Publishers
- Advertising
- Retail
- Reporting
- Product
- E-Commerce
---

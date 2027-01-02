---
api_specs:
- filename: bybe-clips-api-openapi.yml
  format: yaml
  label: BYBE Clips API
  slug: bybe-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bybe/openapi/bybe-clips-api-openapi.yml
- filename: bybe-consumers-api-openapi.yml
  format: yaml
  label: BYBE Consumers API
  slug: bybe-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bybe/openapi/bybe-consumers-api-openapi.yml
- filename: bybe-manufacturers-api-openapi.yml
  format: yaml
  label: BYBE Manufacturers API
  slug: bybe-manufacturers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bybe/openapi/bybe-manufacturers-api-openapi.yml
- filename: bybe-offers-api-openapi.yml
  format: yaml
  label: BYBE Offers API
  slug: bybe-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bybe/openapi/bybe-offers-api-openapi.yml
- filename: bybe-products-api-openapi.yml
  format: yaml
  label: BYBE Products API
  slug: bybe-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bybe/openapi/bybe-products-api-openapi.yml
- filename: bybe-redemptions-api-openapi.yml
  format: yaml
  label: BYBE Redemptions API
  slug: bybe-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bybe/openapi/bybe-redemptions-api-openapi.yml
- filename: bybe-stores-api-openapi.yml
  format: yaml
  label: BYBE Stores API
  slug: bybe-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bybe/openapi/bybe-stores-api-openapi.yml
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
  domain: bybe.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bybe.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: bybe.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: docs.bybe.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.bybe.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BYBE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BYBE, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BYBE
provider_slug: bybe
slug: bybe-domain-security
source_filename: bybe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bybe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\n- host: docs.bybe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\n- host: api.bybe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bybe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bybe.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bybe/security/bybe-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Alcohol
- Beverages
- Promotions
- Rebates
- Marketing
- Retail
- Consumer Packaged Goods
- Loyalty
- Payments
- Disbursements
- Compliance
---

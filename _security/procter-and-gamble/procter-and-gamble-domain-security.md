---
api_specs:
- filename: procter-and-gamble-orders-api-openapi.yml
  format: yaml
  label: Procter & Gamble Orders API
  slug: procter-and-gamble-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procter-and-gamble/openapi/procter-and-gamble-orders-api-openapi.yml
- filename: procter-and-gamble-products-api-openapi.yml
  format: yaml
  label: Procter & Gamble Products API
  slug: procter-and-gamble-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procter-and-gamble/openapi/procter-and-gamble-products-api-openapi.yml
- filename: procter-and-gamble-supply-chain-api-openapi.yml
  format: yaml
  label: Procter & Gamble Supply Chain API
  slug: procter-and-gamble-supply-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procter-and-gamble/openapi/procter-and-gamble-supply-chain-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pg.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jun 22 23:59:59 2027 GMT
  host: us.pg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 23:59:59 2027 GMT
  host: developer.pg.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Procter & Gamble Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Procter & Gamble, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Procter & Gamble
provider_slug: procter-and-gamble
slug: procter-and-gamble-domain-security
source_filename: procter-and-gamble-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: us.pg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.pg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pg.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/procter-and-gamble/security/procter-and-gamble-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consumer Goods
- Manufacturing
- Retail
- Supply Chain
- Fortune 100
- Consumer Packaged Goods
---

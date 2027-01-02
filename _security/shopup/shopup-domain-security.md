---
api_specs:
- filename: shopup-areas-api-openapi.yml
  format: yaml
  label: ShopUp Areas API
  slug: shopup-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopup/openapi/shopup-areas-api-openapi.yml
- filename: shopup-parcels-api-openapi.yml
  format: yaml
  label: ShopUp Parcels API
  slug: shopup-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopup/openapi/shopup-parcels-api-openapi.yml
- filename: shopup-pickup-stores-api-openapi.yml
  format: yaml
  label: ShopUp Pickup Stores API
  slug: shopup-pickup-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopup/openapi/shopup-pickup-stores-api-openapi.yml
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
  domain: shopup.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: redx.com.bd
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 00:43:44 2027 GMT
  host: shopup.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: redx.com.bd
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: openapi.redx.com.bd
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ShopUp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShopUp, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ShopUp
provider_slug: shopup
slug: shopup-domain-security
source_filename: shopup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopup.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:43:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: redx.com.bd\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: openapi.redx.com.bd\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: shopup.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: redx.com.bd\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopup/security/shopup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Logistics
- Couriers
- Last Mile Delivery
- B2B Commerce
- Bangladesh
- E-Commerce
- Fintech
---

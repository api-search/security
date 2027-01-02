---
api_specs:
- filename: commoditypriceapi-commoditypriceapi-api-api-openapi.yml
  format: yaml
  label: CommodityPriceAPI CommodityPriceAPI API
  slug: commoditypriceapi-commoditypriceapi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commoditypriceapi/openapi/commoditypriceapi-commoditypriceapi-api-api-openapi.yml
- filename: commoditypriceapi-rates-api-openapi.yml
  format: yaml
  label: CommodityPriceAPI Rates API
  slug: commoditypriceapi-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commoditypriceapi/openapi/commoditypriceapi-rates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: commoditypriceapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 23:02:02 2027 GMT
  host: commoditypriceapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:02:45 2027 GMT
  host: api.commoditypriceapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CommodityPriceAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CommodityPriceAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: CommodityPriceAPI
provider_slug: commoditypriceapi
slug: commoditypriceapi-domain-security
source_filename: commoditypriceapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commoditypriceapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:02:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.commoditypriceapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:02:45 2027 GMT\n  hsts: null\ndomains:\n- domain: commoditypriceapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commoditypriceapi/security/commoditypriceapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Commodities
- Finance
- Real-Time
---

---
api_specs:
- filename: buysense-online-products-api-openapi.yml
  format: yaml
  label: BuySense Products API
  slug: buysense-online-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-products-api-openapi.yml
- filename: buysense-online-quotes-api-openapi.yml
  format: yaml
  label: BuySense Quotes API
  slug: buysense-online-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-quotes-api-openapi.yml
- filename: buysense-online-rfqs-api-openapi.yml
  format: yaml
  label: BuySense Rfqs API
  slug: buysense-online-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-rfqs-api-openapi.yml
- filename: buysense-online-usage-api-openapi.yml
  format: yaml
  label: BuySense Usage API
  slug: buysense-online-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-usage-api-openapi.yml
- filename: buysense-online-watches-api-openapi.yml
  format: yaml
  label: BuySense Watches API
  slug: buysense-online-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-watches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buysense.online
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 09:27:33 2027 GMT
  host: buysense.online
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BuySense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuySense, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BuySense
provider_slug: buysense-online
slug: buysense-online-domain-security
source_filename: buysense-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buysense.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 09:27:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buysense.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buysense-online/security/buysense-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Search
- Price Comparison
- Quotation Analysis
- AI Agents
---

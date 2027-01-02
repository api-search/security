---
api_specs:
- filename: everbee-com-keywords-api-openapi.yml
  format: yaml
  label: EverBee Keywords API
  slug: everbee-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-keywords-api-openapi.yml
- filename: everbee-com-listings-api-openapi.yml
  format: yaml
  label: EverBee Listings API
  slug: everbee-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-listings-api-openapi.yml
- filename: everbee-com-product-ideas-api-openapi.yml
  format: yaml
  label: EverBee Product Ideas API
  slug: everbee-com-product-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-product-ideas-api-openapi.yml
- filename: everbee-com-shops-api-openapi.yml
  format: yaml
  label: EverBee Shops API
  slug: everbee-com-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-shops-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: everbee.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: everbee.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EverBee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EverBee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EverBee
provider_slug: everbee-com
slug: everbee-com-domain-security
source_filename: everbee-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everbee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: everbee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everbee-com/security/everbee-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SaaS
- E-commerce
- Analytics
- Etsy
- Product Research
---

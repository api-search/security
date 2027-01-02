---
api_specs:
- filename: ecommercedataapi-com-amazon-keywords-api-openapi.yml
  format: yaml
  label: ecommercedataapi-com Amazon Keywords API
  slug: ecommercedataapi-com-amazon-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecommercedataapi-com/openapi/ecommercedataapi-com-amazon-keywords-api-openapi.yml
- filename: ecommercedataapi-com-amazon-markets-api-openapi.yml
  format: yaml
  label: ecommercedataapi-com Amazon Markets API
  slug: ecommercedataapi-com-amazon-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecommercedataapi-com/openapi/ecommercedataapi-com-amazon-markets-api-openapi.yml
- filename: ecommercedataapi-com-amazon-products-api-openapi.yml
  format: yaml
  label: ecommercedataapi-com Amazon Products API
  slug: ecommercedataapi-com-amazon-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecommercedataapi-com/openapi/ecommercedataapi-com-amazon-products-api-openapi.yml
- filename: ecommercedataapi-com-amazon-traffic-api-openapi.yml
  format: yaml
  label: ecommercedataapi-com Amazon Traffic API
  slug: ecommercedataapi-com-amazon-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecommercedataapi-com/openapi/ecommercedataapi-com-amazon-traffic-api-openapi.yml
- filename: ecommercedataapi-com-global-trademarks-api-openapi.yml
  format: yaml
  label: ecommercedataapi-com Global Trademarks API
  slug: ecommercedataapi-com-global-trademarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecommercedataapi-com/openapi/ecommercedataapi-com-global-trademarks-api-openapi.yml
- filename: ecommercedataapi-com-tools-api-openapi.yml
  format: yaml
  label: ecommercedataapi-com Tools API
  slug: ecommercedataapi-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecommercedataapi-com/openapi/ecommercedataapi-com-tools-api-openapi.yml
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
  domain: ecommercedataapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 16:00:40 2027 GMT
  host: ecommercedataapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ecommercedataapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ecommercedataapi-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ecommercedataapi-com
provider_slug: ecommercedataapi-com
slug: ecommercedataapi-com-domain-security
source_filename: ecommercedataapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ecommercedataapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 16:00:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ecommercedataapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecommercedataapi-com/security/ecommercedataapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Data
- Amazon
- Market Research
---

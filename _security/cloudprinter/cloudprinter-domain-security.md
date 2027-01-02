---
api_specs:
- filename: cloudprinter-orders-api-openapi.yml
  format: yaml
  label: Cloudprinter Orders API
  slug: cloudprinter-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudprinter/openapi/cloudprinter-orders-api-openapi.yml
- filename: cloudprinter-products-api-openapi.yml
  format: yaml
  label: Cloudprinter Products API
  slug: cloudprinter-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudprinter/openapi/cloudprinter-products-api-openapi.yml
- filename: cloudprinter-quotes-api-openapi.yml
  format: yaml
  label: Cloudprinter Quotes API
  slug: cloudprinter-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudprinter/openapi/cloudprinter-quotes-api-openapi.yml
- filename: cloudprinter-shipping-api-openapi.yml
  format: yaml
  label: Cloudprinter Shipping API
  slug: cloudprinter-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudprinter/openapi/cloudprinter-shipping-api-openapi.yml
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
  domain: cloudprinter.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: www.cloudprinter.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 16 14:14:06 2027 GMT
  host: docs.cloudprinter.com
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
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: api.cloudprinter.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cloudprinter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudprinter, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cloudprinter
provider_slug: cloudprinter
slug: cloudprinter-domain-security
source_filename: cloudprinter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudprinter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cloudprinter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 14:14:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cloudprinter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cloudprinter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudprinter/security/cloudprinter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Print on Demand
- Print Fulfillment
- Printing
- Order
- Logistics
---

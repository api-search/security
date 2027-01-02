---
api_specs:
- filename: gooten-orders-api-openapi.yml
  format: yaml
  label: Gooten Orders API
  slug: gooten-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooten/openapi/gooten-orders-api-openapi.yml
- filename: gooten-print-assets-api-openapi.yml
  format: yaml
  label: Gooten Print Assets API
  slug: gooten-print-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooten/openapi/gooten-print-assets-api-openapi.yml
- filename: gooten-products-api-openapi.yml
  format: yaml
  label: Gooten Products API
  slug: gooten-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooten/openapi/gooten-products-api-openapi.yml
- filename: gooten-shipping-api-openapi.yml
  format: yaml
  label: Gooten Shipping API
  slug: gooten-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gooten/openapi/gooten-shipping-api-openapi.yml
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
  domain: gooten.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: print.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: www.gooten.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.print.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Gooten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gooten, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gooten
provider_slug: gooten
slug: gooten-domain-security
source_filename: gooten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gooten.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.print.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: gooten.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: print.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gooten/security/gooten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Print on Demand
- Fulfillment
- Manufacturing
- E-Commerce
- Dropshipping
- Custom Products
---

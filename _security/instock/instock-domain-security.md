---
api_specs:
- filename: instock-articles-api-openapi.yml
  format: yaml
  label: Instock Articles API
  slug: instock-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instock/openapi/instock-articles-api-openapi.yml
- filename: instock-inventory-api-openapi.yml
  format: yaml
  label: Instock Inventory API
  slug: instock-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instock/openapi/instock-inventory-api-openapi.yml
- filename: instock-moves-api-openapi.yml
  format: yaml
  label: Instock Moves API
  slug: instock-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instock/openapi/instock-moves-api-openapi.yml
- filename: instock-orders-api-openapi.yml
  format: yaml
  label: Instock Orders API
  slug: instock-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instock/openapi/instock-orders-api-openapi.yml
- filename: instock-ordertasks-api-openapi.yml
  format: yaml
  label: Instock Ordertasks API
  slug: instock-ordertasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instock/openapi/instock-ordertasks-api-openapi.yml
- filename: instock-sites-api-openapi.yml
  format: yaml
  label: Instock Sites API
  slug: instock-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instock/openapi/instock-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: instock.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 13:21:18 2027 GMT
  host: instock.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 13:21:18 2027 GMT
  host: api.instock.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Instock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instock, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Instock
provider_slug: instock
slug: instock-domain-security
source_filename: instock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instock.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:21:18 2027 GMT\n  hsts: false\n- host: api.instock.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:21:18 2027 GMT\n  hsts: null\ndomains:\n- domain: instock.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instock/security/instock-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Robotics
- Warehouse Automation
- Fulfillment
- Logistics
- ASRS
- Supply Chain
- Inventory
---

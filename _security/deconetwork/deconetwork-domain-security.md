---
api_specs:
- filename: deconetwork-inventory-api-openapi.yml
  format: yaml
  label: DecoNetwork Inventory API
  slug: deconetwork-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deconetwork/openapi/deconetwork-inventory-api-openapi.yml
- filename: deconetwork-orders-api-openapi.yml
  format: yaml
  label: DecoNetwork Orders API
  slug: deconetwork-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deconetwork/openapi/deconetwork-orders-api-openapi.yml
- filename: deconetwork-products-api-openapi.yml
  format: yaml
  label: DecoNetwork Products API
  slug: deconetwork-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deconetwork/openapi/deconetwork-products-api-openapi.yml
- filename: deconetwork-purchase-orders-api-openapi.yml
  format: yaml
  label: DecoNetwork Purchase Orders API
  slug: deconetwork-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deconetwork/openapi/deconetwork-purchase-orders-api-openapi.yml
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
  domain: deconetwork.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 13:19:08 2027 GMT
  host: www.deconetwork.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 23:51:00 2027 GMT
  host: developer.deconetwork.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DecoNetwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DecoNetwork, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DecoNetwork
provider_slug: deconetwork
slug: deconetwork-domain-security
source_filename: deconetwork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deconetwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 13:19:08 2027 GMT\n  hsts: false\n- host: developer.deconetwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:51:00 2027 GMT\n  hsts: false\ndomains:\n- domain: deconetwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deconetwork/security/deconetwork-domain-security.yml
summary_line: TLSv1.3
tags:
- Custom Apparel
- Web-to-Print
- Print Shop Management
- Order
- Product
- Inventory
- Production Workflow
- E-Commerce
---

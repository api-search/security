---
api_specs:
- filename: volkswagen-catalog-api-openapi.yml
  format: yaml
  label: Volkswagen Catalog API
  slug: volkswagen-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volkswagen/openapi/volkswagen-catalog-api-openapi.yml
- filename: volkswagen-configuration-api-openapi.yml
  format: yaml
  label: Volkswagen Configuration API
  slug: volkswagen-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volkswagen/openapi/volkswagen-configuration-api-openapi.yml
- filename: volkswagen-information-api-openapi.yml
  format: yaml
  label: Volkswagen Information API
  slug: volkswagen-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volkswagen/openapi/volkswagen-information-api-openapi.yml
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
  domain: volkswagenag.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: volkswagenag.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  2 10:49:34 2027 GMT
  host: okapi-ddp.productdata.volkswagenag.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: productdata.volkswagenag.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Volkswagen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volkswagen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Volkswagen
provider_slug: volkswagen
slug: volkswagen-domain-security
source_filename: volkswagen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volkswagenag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: okapi-ddp.productdata.volkswagenag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 10:49:34 2027 GMT\n  hsts: null\n- host: productdata.volkswagenag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: volkswagenag.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volkswagen/security/volkswagen-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Automobiles
- Cars
- Vehicles
- Automotive
- Vehicle Configuration
---

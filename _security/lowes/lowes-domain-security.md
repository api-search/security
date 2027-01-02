---
api_specs:
- filename: lowes-inventory-api-openapi.yml
  format: yaml
  label: Lowe's Inventory API
  slug: lowes-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lowes/openapi/lowes-inventory-api-openapi.yml
- filename: lowes-products-api-openapi.yml
  format: yaml
  label: Lowe's Products API
  slug: lowes-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lowes/openapi/lowes-products-api-openapi.yml
- filename: lowes-stores-api-openapi.yml
  format: yaml
  label: Lowe's Stores API
  slug: lowes-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lowes/openapi/lowes-stores-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 128 issuewild "sectigo.com"
  - 128 issue "sectigo.com"
  - 128 iodef "mailto:SSL_Certificate_Management@lowes.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lowes.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: portal.apim.lowes.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: www.lowes.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: apis.lowes.com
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
name: Lowe's Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lowe''s, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lowe's
provider_slug: lowes
slug: lowes-domain-security
source_filename: lowes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.apim.lowes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.lowes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\n- host: apis.lowes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lowes.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"sectigo.com\"\n  - 128 issue \"sectigo.com\"\n  - 128 iodef \"mailto:SSL_Certificate_Management@lowes.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - cisco\n  - facebook\n  - google\n\
  \  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lowes/security/lowes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Home Improvement
- Product
- Retail
- Fortune 100
---

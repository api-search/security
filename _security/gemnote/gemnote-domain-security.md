---
api_specs:
- filename: gemnote-gifts-api-openapi.yml
  format: yaml
  label: Gemnote Gifts API
  slug: gemnote-gifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemnote/openapi/gemnote-gifts-api-openapi.yml
- filename: gemnote-greeting-cards-api-openapi.yml
  format: yaml
  label: Gemnote Greeting Cards API
  slug: gemnote-greeting-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemnote/openapi/gemnote-greeting-cards-api-openapi.yml
- filename: gemnote-shipments-api-openapi.yml
  format: yaml
  label: Gemnote Shipments API
  slug: gemnote-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemnote/openapi/gemnote-shipments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gemnote.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 21 22:20:00 2027 GMT
  host: www.gemnote.com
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
- cert_expires: Feb 15 06:59:16 2027 GMT
  host: api.gemnote.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 01:49:14 2027 GMT
  host: sandbox.gemnote.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gemnote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gemnote, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gemnote
provider_slug: gemnote
slug: gemnote-domain-security
source_filename: gemnote-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gemnote.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:20:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gemnote.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:59:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sandbox.gemnote.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:49:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gemnote.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gemnote/security/gemnote-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Corporate Gifting
- Swag Management
- Branded Merchandise
- Fulfillment
- E-Commerce
- Shipping
- Y Combinator
---

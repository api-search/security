---
api_specs:
- filename: shipday-assignment-api-openapi.yml
  format: yaml
  label: Shipday Assignment API
  slug: shipday-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipday/openapi/shipday-assignment-api-openapi.yml
- filename: shipday-drivers-api-openapi.yml
  format: yaml
  label: Shipday Drivers API
  slug: shipday-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipday/openapi/shipday-drivers-api-openapi.yml
- filename: shipday-on-demand-delivery-api-openapi.yml
  format: yaml
  label: Shipday On-Demand Delivery API
  slug: shipday-on-demand-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipday/openapi/shipday-on-demand-delivery-api-openapi.yml
- filename: shipday-orders-api-openapi.yml
  format: yaml
  label: Shipday Orders API
  slug: shipday-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipday/openapi/shipday-orders-api-openapi.yml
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
  domain: shipday.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar 13 00:32:20 2027 GMT
  host: www.shipday.com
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
- cert_expires: Jan 30 03:58:17 2027 GMT
  host: docs.shipday.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.shipday.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shipday Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shipday, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shipday
provider_slug: shipday
slug: shipday-domain-security
source_filename: shipday-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shipday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 00:32:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.shipday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:58:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shipday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: shipday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipday/security/shipday-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Delivery
- Logistics
- Last Mile Delivery
- Local Delivery
- Dispatch
---

---
api_specs:
- filename: blue-yonder-inventory-api-openapi.yml
  format: yaml
  label: blue-yonder Inventory API
  slug: blue-yonder-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-yonder/openapi/blue-yonder-inventory-api-openapi.yml
- filename: blue-yonder-orders-api-openapi.yml
  format: yaml
  label: blue-yonder Orders API
  slug: blue-yonder-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-yonder/openapi/blue-yonder-orders-api-openapi.yml
- filename: blue-yonder-receipts-api-openapi.yml
  format: yaml
  label: blue-yonder Receipts API
  slug: blue-yonder-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-yonder/openapi/blue-yonder-receipts-api-openapi.yml
- filename: blue-yonder-tasks-api-openapi.yml
  format: yaml
  label: blue-yonder Tasks API
  slug: blue-yonder-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-yonder/openapi/blue-yonder-tasks-api-openapi.yml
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
  domain: blueyonder.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 21:03:32 2027 GMT
  host: blueyonder.com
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
- cert_expires: Feb  4 21:03:32 2027 GMT
  host: info.blueyonder.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blue Yonder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Yonder, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Blue Yonder
provider_slug: blue-yonder
slug: blue-yonder-domain-security
source_filename: blue-yonder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blueyonder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:03:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: info.blueyonder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:03:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blueyonder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blue-yonder/security/blue-yonder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Supply Chain
- Forecasting
- Retail
- Logistics
- API Management
---

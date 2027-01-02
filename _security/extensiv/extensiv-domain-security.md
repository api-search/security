---
api_specs:
- filename: extensiv-authentication-api-openapi.yml
  format: yaml
  label: Extensiv Authentication API
  slug: extensiv-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extensiv/openapi/extensiv-authentication-api-openapi.yml
- filename: extensiv-customers-api-openapi.yml
  format: yaml
  label: Extensiv Customers API
  slug: extensiv-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extensiv/openapi/extensiv-customers-api-openapi.yml
- filename: extensiv-inventory-api-openapi.yml
  format: yaml
  label: Extensiv Inventory API
  slug: extensiv-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extensiv/openapi/extensiv-inventory-api-openapi.yml
- filename: extensiv-items-api-openapi.yml
  format: yaml
  label: Extensiv Items API
  slug: extensiv-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extensiv/openapi/extensiv-items-api-openapi.yml
- filename: extensiv-orders-api-openapi.yml
  format: yaml
  label: Extensiv Orders API
  slug: extensiv-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extensiv/openapi/extensiv-orders-api-openapi.yml
- filename: extensiv-receivers-api-openapi.yml
  format: yaml
  label: Extensiv Receivers API
  slug: extensiv-receivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extensiv/openapi/extensiv-receivers-api-openapi.yml
- filename: extensiv-warehouses-api-openapi.yml
  format: yaml
  label: Extensiv Warehouses API
  slug: extensiv-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extensiv/openapi/extensiv-warehouses-api-openapi.yml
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
  domain: extensiv.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: secure-wms.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 22:12:40 2027 GMT
  host: www.extensiv.com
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
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: developer.extensiv.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 24 00:09:14 2027 GMT
  host: secure-wms.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Extensiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Extensiv, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Extensiv
provider_slug: extensiv
slug: extensiv-domain-security
source_filename: extensiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.extensiv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:12:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.extensiv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\n- host: secure-wms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 24 00:09:14 2027 GMT\n  hsts: false\ndomains:\n- domain: extensiv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n\
  \  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: secure-wms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extensiv/security/extensiv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- 3PL
- Warehouse Management
- WMS
- Order Management
- Inventory
- Fulfillment
- Logistics
- Supply Chain
- Order
- SecureWMS
- Extensiv
---

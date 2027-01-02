---
api_specs:
- filename: orderdesk-inventory-items-api-openapi.yml
  format: yaml
  label: Order Desk Inventory Items API
  slug: orderdesk-inventory-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderdesk/openapi/orderdesk-inventory-items-api-openapi.yml
- filename: orderdesk-order-items-api-openapi.yml
  format: yaml
  label: Order Desk Order Items API
  slug: orderdesk-order-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderdesk/openapi/orderdesk-order-items-api-openapi.yml
- filename: orderdesk-orders-api-openapi.yml
  format: yaml
  label: Order Desk Orders API
  slug: orderdesk-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderdesk/openapi/orderdesk-orders-api-openapi.yml
- filename: orderdesk-shipments-api-openapi.yml
  format: yaml
  label: Order Desk Shipments API
  slug: orderdesk-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderdesk/openapi/orderdesk-shipments-api-openapi.yml
- filename: orderdesk-store-api-openapi.yml
  format: yaml
  label: Order Desk Store API
  slug: orderdesk-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderdesk/openapi/orderdesk-store-api-openapi.yml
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
  domain: orderdesk.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orderdesk.me
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 04:17:00 2027 GMT
  host: www.orderdesk.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 04:16:49 2027 GMT
  host: apidocs.orderdesk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: app.orderdesk.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Order Desk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Order Desk, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Order Desk
provider_slug: orderdesk
slug: orderdesk-domain-security
source_filename: orderdesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.orderdesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 04:17:00 2027 GMT\n  hsts: false\n- host: apidocs.orderdesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 04:16:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.orderdesk.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: orderdesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: orderdesk.me\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orderdesk/security/orderdesk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Order Management
- Fulfillment
- Dropshipping
- Inventory
- Shipping
---

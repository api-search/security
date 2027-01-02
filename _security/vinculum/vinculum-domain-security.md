---
api_specs:
- filename: vinculum-advance-shipping-notice-api-openapi.yml
  format: yaml
  label: Vinculum Advance Shipping Notice API
  slug: vinculum-advance-shipping-notice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-advance-shipping-notice-api-openapi.yml
- filename: vinculum-authentication-process-api-openapi.yml
  format: yaml
  label: Vinculum Authentication Process API
  slug: vinculum-authentication-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-authentication-process-api-openapi.yml
- filename: vinculum-common-api-openapi.yml
  format: yaml
  label: Vinculum Common API
  slug: vinculum-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-common-api-openapi.yml
- filename: vinculum-courier-allocation-process-api-openapi.yml
  format: yaml
  label: Vinculum Courier Allocation Process API
  slug: vinculum-courier-allocation-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-courier-allocation-process-api-openapi.yml
- filename: vinculum-inbounds-api-openapi.yml
  format: yaml
  label: Vinculum Inbounds API
  slug: vinculum-inbounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-inbounds-api-openapi.yml
- filename: vinculum-listing-managment-api-openapi.yml
  format: yaml
  label: Vinculum Listing Managment API
  slug: vinculum-listing-managment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-listing-managment-api-openapi.yml
- filename: vinculum-manifest-api-openapi.yml
  format: yaml
  label: Vinculum Manifest API
  slug: vinculum-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-manifest-api-openapi.yml
- filename: vinculum-order-managment-api-openapi.yml
  format: yaml
  label: Vinculum Order Managment API
  slug: vinculum-order-managment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-order-managment-api-openapi.yml
- filename: vinculum-order-returns-api-openapi.yml
  format: yaml
  label: Vinculum Order Returns API
  slug: vinculum-order-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-order-returns-api-openapi.yml
- filename: vinculum-orders-api-openapi.yml
  format: yaml
  label: Vinculum Orders API
  slug: vinculum-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-orders-api-openapi.yml
- filename: vinculum-products-api-openapi.yml
  format: yaml
  label: Vinculum Products API
  slug: vinculum-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-products-api-openapi.yml
- filename: vinculum-purchase-orders-api-openapi.yml
  format: yaml
  label: Vinculum Purchase Orders API
  slug: vinculum-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-purchase-orders-api-openapi.yml
- filename: vinculum-putaway-api-openapi.yml
  format: yaml
  label: Vinculum Putaway API
  slug: vinculum-putaway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-putaway-api-openapi.yml
- filename: vinculum-return-to-vendor-api-openapi.yml
  format: yaml
  label: Vinculum Return to Vendor API
  slug: vinculum-return-to-vendor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-return-to-vendor-api-openapi.yml
- filename: vinculum-stock-api-openapi.yml
  format: yaml
  label: Vinculum Stock API
  slug: vinculum-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-stock-api-openapi.yml
- filename: vinculum-transfers-api-openapi.yml
  format: yaml
  label: Vinculum Transfers API
  slug: vinculum-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-transfers-api-openapi.yml
- filename: vinculum-vendors-api-openapi.yml
  format: yaml
  label: Vinculum Vendors API
  slug: vinculum-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinculum/openapi/vinculum-vendors-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vinculumgroup.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vineretail.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 19:36:01 2027 GMT
  host: www.vinculumgroup.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 18 00:06:20 2027 GMT
  host: erp.vineretail.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 17:30:44 2027 GMT
  host: static.vineretail.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vinculum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vinculum, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Vinculum
provider_slug: vinculum
slug: vinculum-domain-security
source_filename: vinculum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vinculumgroup.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: erp.vineretail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 00:06:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: static.vineretail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:30:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: vinculumgroup.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n\
  \  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vineretail.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vinculum/security/vinculum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Omnichannel
- Order Management
- Warehouse Management
- Inventory
- Retail
- Marketplace
---

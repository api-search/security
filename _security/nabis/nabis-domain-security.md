---
api_specs:
- filename: nabis-collection-api-openapi.yml
  format: yaml
  label: Nabis Collection API
  slug: nabis-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-collection-api-openapi.yml
- filename: nabis-inventory-api-openapi.yml
  format: yaml
  label: Nabis Inventory API
  slug: nabis-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-inventory-api-openapi.yml
- filename: nabis-inventory-history-api-openapi.yml
  format: yaml
  label: Nabis Inventory History API
  slug: nabis-inventory-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-inventory-history-api-openapi.yml
- filename: nabis-invoice-api-openapi.yml
  format: yaml
  label: Nabis Invoice API
  slug: nabis-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-invoice-api-openapi.yml
- filename: nabis-invoices-api-openapi.yml
  format: yaml
  label: Nabis Invoices API
  slug: nabis-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-invoices-api-openapi.yml
- filename: nabis-nabisdaysoff-api-openapi.yml
  format: yaml
  label: Nabis Days Off API
  slug: nabis-nabisdaysoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-nabisdaysoff-api-openapi.yml
- filename: nabis-ny-inventory-api-openapi.yml
  format: yaml
  label: Nabis NY Inventory API
  slug: nabis-ny-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-ny-inventory-api-openapi.yml
- filename: nabis-ny-invoice-api-openapi.yml
  format: yaml
  label: Nabis NY Invoice API
  slug: nabis-ny-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-ny-invoice-api-openapi.yml
- filename: nabis-ny-order-api-openapi.yml
  format: yaml
  label: Nabis NY Order API
  slug: nabis-ny-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-ny-order-api-openapi.yml
- filename: nabis-ny-retailer-api-openapi.yml
  format: yaml
  label: Nabis NY Retailer API
  slug: nabis-ny-retailer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-ny-retailer-api-openapi.yml
- filename: nabis-nywarehouse-api-openapi.yml
  format: yaml
  label: Nabis NY Warehouse API
  slug: nabis-nywarehouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-nywarehouse-api-openapi.yml
- filename: nabis-order-api-openapi.yml
  format: yaml
  label: Nabis Order API
  slug: nabis-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-order-api-openapi.yml
- filename: nabis-orders-api-openapi.yml
  format: yaml
  label: Nabis Orders API
  slug: nabis-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-orders-api-openapi.yml
- filename: nabis-retailer-api-openapi.yml
  format: yaml
  label: Nabis Retailer API
  slug: nabis-retailer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-retailer-api-openapi.yml
- filename: nabis-sku-api-openapi.yml
  format: yaml
  label: Nabis Sku API
  slug: nabis-sku-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-sku-api-openapi.yml
- filename: nabis-skubatch-api-openapi.yml
  format: yaml
  label: Nabis Skubatch API
  slug: nabis-skubatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-skubatch-api-openapi.yml
- filename: nabis-universal-cannabis-labeling-api-openapi.yml
  format: yaml
  label: Nabis Universal Cannabis Labeling API
  slug: nabis-universal-cannabis-labeling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-universal-cannabis-labeling-api-openapi.yml
- filename: nabis-warehouses-api-openapi.yml
  format: yaml
  label: Nabis Warehouses API
  slug: nabis-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabis/openapi/nabis-warehouses-api-openapi.yml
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
  domain: nabis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nabis.pro
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 04:30:10 2027 GMT
  host: www.nabis.com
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
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: developers.nabis.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 26 01:16:09 2027 GMT
  host: platform-api.nabis.pro
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nabis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nabis, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nabis
provider_slug: nabis
slug: nabis-domain-security
source_filename: nabis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nabis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:30:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.nabis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: false\n- host: platform-api.nabis.pro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 26 01:16:09 2027 GMT\n  hsts: null\ndomains:\n- domain: nabis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nabis.pro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nabis/security/nabis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cannabis
- Distribution
- Wholesale
- Marketplace
- Logistics
- Supply Chain
- Inventory
- Order
- Invoicing
- Retail
- Compliance
- Track and Trace
- California
- New York
---

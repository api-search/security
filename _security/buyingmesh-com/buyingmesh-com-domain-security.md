---
api_specs:
- filename: buyingmesh-com-admin-api-openapi.yml
  format: yaml
  label: BuyingMesh Admin API
  slug: buyingmesh-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-admin-api-openapi.yml
- filename: buyingmesh-com-buyer-confirmations-api-openapi.yml
  format: yaml
  label: BuyingMesh Buyer Confirmations API
  slug: buyingmesh-com-buyer-confirmations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-buyer-confirmations-api-openapi.yml
- filename: buyingmesh-com-inquiries-api-openapi.yml
  format: yaml
  label: BuyingMesh Inquiries API
  slug: buyingmesh-com-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-inquiries-api-openapi.yml
- filename: buyingmesh-com-landed-cost-api-openapi.yml
  format: yaml
  label: BuyingMesh Landed Cost API
  slug: buyingmesh-com-landed-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-landed-cost-api-openapi.yml
- filename: buyingmesh-com-merchant-api-openapi.yml
  format: yaml
  label: BuyingMesh Merchant API
  slug: buyingmesh-com-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-merchant-api-openapi.yml
- filename: buyingmesh-com-orders-api-openapi.yml
  format: yaml
  label: BuyingMesh Orders API
  slug: buyingmesh-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-orders-api-openapi.yml
- filename: buyingmesh-com-products-api-openapi.yml
  format: yaml
  label: BuyingMesh Products API
  slug: buyingmesh-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-products-api-openapi.yml
- filename: buyingmesh-com-quotes-api-openapi.yml
  format: yaml
  label: BuyingMesh Quotes API
  slug: buyingmesh-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-quotes-api-openapi.yml
- filename: buyingmesh-com-shipping-api-openapi.yml
  format: yaml
  label: BuyingMesh Shipping API
  slug: buyingmesh-com-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-shipping-api-openapi.yml
- filename: buyingmesh-com-suppliers-api-openapi.yml
  format: yaml
  label: BuyingMesh Suppliers API
  slug: buyingmesh-com-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-suppliers-api-openapi.yml
- filename: buyingmesh-com-support-api-openapi.yml
  format: yaml
  label: BuyingMesh Support API
  slug: buyingmesh-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-support-api-openapi.yml
- filename: buyingmesh-com-tariffs-api-openapi.yml
  format: yaml
  label: BuyingMesh Tariffs API
  slug: buyingmesh-com-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-tariffs-api-openapi.yml
- filename: buyingmesh-com-webhook-deliveries-api-openapi.yml
  format: yaml
  label: BuyingMesh Webhook Deliveries API
  slug: buyingmesh-com-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-webhook-deliveries-api-openapi.yml
- filename: buyingmesh-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: BuyingMesh Webhook Subscriptions API
  slug: buyingmesh-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyingmesh-com/openapi/buyingmesh-com-webhook-subscriptions-api-openapi.yml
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
  domain: buyingmesh.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 00:23:15 2027 GMT
  host: buyingmesh.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BuyingMesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuyingMesh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BuyingMesh
provider_slug: buyingmesh-com
slug: buyingmesh-com-domain-security
source_filename: buyingmesh-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buyingmesh.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:23:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buyingmesh.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buyingmesh-com/security/buyingmesh-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Procurement
- Artificial Intelligence
- Catalog
- B2B
- Marketplace
---

---
api_specs:
- filename: aqueduct-accountowner-api-openapi.yml
  format: yaml
  label: Aqueduct AccountOwner API
  slug: aqueduct-accountowner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-accountowner-api-openapi.yml
- filename: aqueduct-bill-api-openapi.yml
  format: yaml
  label: Aqueduct Bill API
  slug: aqueduct-bill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-bill-api-openapi.yml
- filename: aqueduct-invoice-api-openapi.yml
  format: yaml
  label: Aqueduct Invoice API
  slug: aqueduct-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-invoice-api-openapi.yml
- filename: aqueduct-pricemodel-api-openapi.yml
  format: yaml
  label: Aqueduct PriceModel API
  slug: aqueduct-pricemodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-pricemodel-api-openapi.yml
- filename: aqueduct-productpurchases-api-openapi.yml
  format: yaml
  label: Aqueduct ProductPurchases API
  slug: aqueduct-productpurchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-productpurchases-api-openapi.yml
- filename: aqueduct-products-api-openapi.yml
  format: yaml
  label: Aqueduct Products API
  slug: aqueduct-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-products-api-openapi.yml
- filename: aqueduct-provisioning-api-openapi.yml
  format: yaml
  label: Aqueduct Provisioning API
  slug: aqueduct-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-provisioning-api-openapi.yml
- filename: aqueduct-subscriptions-api-openapi.yml
  format: yaml
  label: Aqueduct Subscriptions API
  slug: aqueduct-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-subscriptions-api-openapi.yml
- filename: aqueduct-webhooks-api-openapi.yml
  format: yaml
  label: Aqueduct Webhooks API
  slug: aqueduct-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-webhooks-api-openapi.yml
- filename: aqueduct-invoice-line-item-api-openapi.yml
  format: yaml
  label: Aqueduct Invoice Line Item API
  slug: aqueduct-invoice-line-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-invoice-line-item-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tryaqueduct.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.tryaqueduct.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 30 22:44:32 2027 GMT
  host: docs.tryaqueduct.com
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
- host: api.tryaqueduct.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aqueduct Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aqueduct, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Aqueduct
provider_slug: aqueduct
slug: aqueduct-domain-security
source_filename: aqueduct-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tryaqueduct.com\n  https_record:\n    present: false\n  https: false\n- host: docs.tryaqueduct.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:44:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tryaqueduct.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tryaqueduct.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aqueduct/security/aqueduct-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Billing
- Invoicing
- Metering
- Usage-Based
- Subscription
- Payments
---

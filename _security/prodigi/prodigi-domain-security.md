---
api_specs:
- filename: prodigi-orders-api-openapi.yml
  format: yaml
  label: Prodigi Orders API
  slug: prodigi-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-orders-api-openapi.yml
- filename: prodigi-products-api-openapi.yml
  format: yaml
  label: Prodigi Products API
  slug: prodigi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-products-api-openapi.yml
- filename: prodigi-quotes-api-openapi.yml
  format: yaml
  label: Prodigi Quotes API
  slug: prodigi-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-quotes-api-openapi.yml
- filename: prodigi-assets-api-openapi.yml
  format: yaml
  label: Prodigi Assets API
  slug: prodigi-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-assets-api-openapi.yml
- filename: prodigi-billing-api-openapi.yml
  format: yaml
  label: Prodigi Billing API
  slug: prodigi-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-billing-api-openapi.yml
- filename: prodigi-catalogue-api-openapi.yml
  format: yaml
  label: Prodigi Catalogue API
  slug: prodigi-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-catalogue-api-openapi.yml
- filename: prodigi-configuration-api-openapi.yml
  format: yaml
  label: Prodigi Configuration API
  slug: prodigi-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-configuration-api-openapi.yml
- filename: prodigi-sales-channels-api-openapi.yml
  format: yaml
  label: Prodigi Sales Channels API
  slug: prodigi-sales-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-sales-channels-api-openapi.yml
- filename: prodigi-shipments-api-openapi.yml
  format: yaml
  label: Prodigi Shipments API
  slug: prodigi-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-shipments-api-openapi.yml
- filename: prodigi-webhooks-api-openapi.yml
  format: yaml
  label: Prodigi Webhooks API
  slug: prodigi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-webhooks-api-openapi.yml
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
  domain: prodigi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: www.prodigi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.prodigi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.sandbox.prodigi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prodigi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prodigi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prodigi
provider_slug: prodigi
slug: prodigi-domain-security
source_filename: prodigi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prodigi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\n- host: api.prodigi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\n- host: api.sandbox.prodigi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: prodigi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prodigi/security/prodigi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Print on Demand
- Printing
- Dropshipping
- Fulfillment
- E-Commerce
---

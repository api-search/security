---
api_specs:
- filename: getir-auth-api-openapi.yml
  format: yaml
  label: Getir Auth API
  slug: getir-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-auth-api-openapi.yml
- filename: getir-chain-menus-api-openapi.yml
  format: yaml
  label: Getir Chain Menus API
  slug: getir-chain-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-chain-menus-api-openapi.yml
- filename: getir-changelog-api-openapi.yml
  format: yaml
  label: Getir Changelog API
  slug: getir-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-changelog-api-openapi.yml
- filename: getir-food-orders-api-openapi.yml
  format: yaml
  label: Getir Food Orders API
  slug: getir-food-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-food-orders-api-openapi.yml
- filename: getir-health-api-openapi.yml
  format: yaml
  label: Getir Health API
  slug: getir-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-health-api-openapi.yml
- filename: getir-payment-methods-api-openapi.yml
  format: yaml
  label: Getir Payment Methods API
  slug: getir-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-payment-methods-api-openapi.yml
- filename: getir-products-api-openapi.yml
  format: yaml
  label: Getir Products API
  slug: getir-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-products-api-openapi.yml
- filename: getir-restaurants-api-openapi.yml
  format: yaml
  label: Getir Restaurants API
  slug: getir-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getir/openapi/getir-restaurants-api-openapi.yml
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
  domain: getir.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getirapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: getir.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: developers.getir.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 29 00:54:49 2027 GMT
  host: food-external-api-gateway.getirapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Getir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Getir, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Getir
provider_slug: getir
slug: getir-domain-security
source_filename: getir-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getir.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: null\n- host: developers.getir.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: false\n- host: food-external-api-gateway.getirapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:54:49 2027 GMT\n  hsts: null\ndomains:\n- domain: getir.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getirapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getir/security/getir-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Food Delivery
- Grocery Delivery
- On-Demand Delivery
- Logistics
- Restaurant
- Point-of-Sale
- Marketplace
- Turkey
- Partner Integration
---

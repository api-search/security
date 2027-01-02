---
api_specs:
- filename: wareiq-core-api-openapi.yml
  format: yaml
  label: WareIQ Core API
  slug: wareiq-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-core-api-openapi.yml
- filename: wareiq-orders-api-openapi.yml
  format: yaml
  label: WareIQ Orders API
  slug: wareiq-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-orders-api-openapi.yml
- filename: wareiq-products-api-openapi.yml
  format: yaml
  label: WareIQ Products API
  slug: wareiq-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-products-api-openapi.yml
- filename: wareiq-webhooks-api-openapi.yml
  format: yaml
  label: WareIQ Webhooks API
  slug: wareiq-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wareiq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 19:18:39 2027 GMT
  host: www.wareiq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WareIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WareIQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WareIQ
provider_slug: wareiq
slug: wareiq-domain-security
source_filename: wareiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wareiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:18:39 2027 GMT\n  hsts: false\ndomains:\n- domain: wareiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wareiq/security/wareiq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Fulfillment
- Logistics
- Shipping
- Warehousing
- 3PL
- India
- Order Management
---

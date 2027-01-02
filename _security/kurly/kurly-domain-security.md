---
api_specs:
- filename: kurly-authentication-api-openapi.yml
  format: yaml
  label: Kurly Authentication API
  slug: kurly-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurly/openapi/kurly-authentication-api-openapi.yml
- filename: kurly-default-api-openapi.yml
  format: yaml
  label: Kurly 배송운영 정책 API
  slug: kurly-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurly/openapi/kurly-default-api-openapi.yml
- filename: kurly-delivery-tracking-api-openapi.yml
  format: yaml
  label: Kurly Delivery Tracking (배송추적) API
  slug: kurly-delivery-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurly/openapi/kurly-delivery-tracking-api-openapi.yml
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
  domain: kurly.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: kurly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: developers.kurly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: kls.kurly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kurly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kurly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kurly
provider_slug: kurly
slug: kurly-domain-security
source_filename: kurly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kurly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\n- host: developers.kurly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\n- host: kls.kurly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: kurly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kurly/security/kurly-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Technology
- Logistics
- Fulfillment
- Supply Chain
- Delivery
- E-Commerce
- Grocery
- Shipping
- Order Management
- Inventory
- Tracking
- South Korea
---

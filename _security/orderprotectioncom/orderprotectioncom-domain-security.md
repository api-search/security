---
api_specs:
- filename: orderprotectioncom-fulfillments-api-openapi.yml
  format: yaml
  label: Order Protection Fulfillments API
  slug: orderprotectioncom-fulfillments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderprotectioncom/openapi/orderprotectioncom-fulfillments-api-openapi.yml
- filename: orderprotectioncom-order-lookup-api-openapi.yml
  format: yaml
  label: Order Protection Order Lookup API
  slug: orderprotectioncom-order-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderprotectioncom/openapi/orderprotectioncom-order-lookup-api-openapi.yml
- filename: orderprotectioncom-orders-api-openapi.yml
  format: yaml
  label: Order Protection Orders API
  slug: orderprotectioncom-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderprotectioncom/openapi/orderprotectioncom-orders-api-openapi.yml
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
  domain: orderprotection.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 21:46:48 2027 GMT
  host: orderprotection.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Order Protection Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Order Protection, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Order Protection
provider_slug: orderprotectioncom
slug: orderprotectioncom-domain-security
source_filename: orderprotectioncom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orderprotection.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 21:46:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: orderprotection.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orderprotectioncom/security/orderprotectioncom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Artificial Intelligence
- Claims
- E-Commerce
- Software-as-a-Service
---

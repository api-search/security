---
api_specs:
- filename: smartrr-bills-api-openapi.yml
  format: yaml
  label: Smartrr Bills API
  slug: smartrr-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartrr/openapi/smartrr-bills-api-openapi.yml
- filename: smartrr-orders-api-openapi.yml
  format: yaml
  label: Smartrr Orders API
  slug: smartrr-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartrr/openapi/smartrr-orders-api-openapi.yml
- filename: smartrr-plans-api-openapi.yml
  format: yaml
  label: Smartrr Plans API
  slug: smartrr-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartrr/openapi/smartrr-plans-api-openapi.yml
- filename: smartrr-subscribers-api-openapi.yml
  format: yaml
  label: Smartrr Subscribers API
  slug: smartrr-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartrr/openapi/smartrr-subscribers-api-openapi.yml
- filename: smartrr-subscriptions-api-openapi.yml
  format: yaml
  label: Smartrr Subscriptions API
  slug: smartrr-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartrr/openapi/smartrr-subscriptions-api-openapi.yml
- filename: smartrr-webhooks-api-openapi.yml
  format: yaml
  label: Smartrr Webhooks API
  slug: smartrr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartrr/openapi/smartrr-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: smartrr.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 05:38:12 2027 GMT
  host: smartrr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 12:50:11 2027 GMT
  host: api.smartrr.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Smartrr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smartrr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Smartrr
provider_slug: smartrr
slug: smartrr-domain-security
source_filename: smartrr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartrr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:38:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smartrr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:50:11 2027 GMT\n  hsts: false\ndomains:\n- domain: smartrr.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartrr/security/smartrr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Subscription
- Loyalty
- Shopify
- E-Commerce
- Direct to Consumer
- Recurring Revenue
- Subscription Management
---

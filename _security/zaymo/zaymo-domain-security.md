---
api_specs:
- filename: zaymo-custom-actions-api-openapi.yml
  format: yaml
  label: Zaymo Custom Actions API
  slug: zaymo-custom-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-custom-actions-api-openapi.yml
- filename: zaymo-customer-portal-api-openapi.yml
  format: yaml
  label: Zaymo Customer Portal API
  slug: zaymo-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-customer-portal-api-openapi.yml
- filename: zaymo-discounts-api-openapi.yml
  format: yaml
  label: Zaymo Discounts API
  slug: zaymo-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-discounts-api-openapi.yml
- filename: zaymo-reactivate-api-openapi.yml
  format: yaml
  label: Zaymo Reactivate API
  slug: zaymo-reactivate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-reactivate-api-openapi.yml
- filename: zaymo-swap-up-api-openapi.yml
  format: yaml
  label: Zaymo Swap Up API
  slug: zaymo-swap-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-swap-up-api-openapi.yml
- filename: zaymo-upsells-api-openapi.yml
  format: yaml
  label: Zaymo Upsells API
  slug: zaymo-upsells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-upsells-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zaymo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Mar  6 23:07:00 2027 GMT
  host: zaymo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zaymo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zaymo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zaymo
provider_slug: zaymo
slug: zaymo-domain-security
source_filename: zaymo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zaymo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:07:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zaymo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zaymo/security/zaymo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Interactive Email
- Subscription
- E-Commerce
- Marketing
- AMP Email
- Email
- Shopify
- Klaviyo
- MCP
- Upsells
---

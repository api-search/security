---
api_specs:
- filename: esimker-com-account-api-openapi.yml
  format: yaml
  label: esimker Account API
  slug: esimker-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-account-api-openapi.yml
- filename: esimker-com-blog-api-openapi.yml
  format: yaml
  label: esimker Blog API
  slug: esimker-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-blog-api-openapi.yml
- filename: esimker-com-catalog-api-openapi.yml
  format: yaml
  label: esimker Catalog API
  slug: esimker-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-catalog-api-openapi.yml
- filename: esimker-com-orders-api-openapi.yml
  format: yaml
  label: esimker Orders API
  slug: esimker-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-orders-api-openapi.yml
- filename: esimker-com-pages-api-openapi.yml
  format: yaml
  label: esimker Pages API
  slug: esimker-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-pages-api-openapi.yml
- filename: esimker-com-rates-api-openapi.yml
  format: yaml
  label: esimker Rates API
  slug: esimker-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-rates-api-openapi.yml
- filename: esimker-com-reseller-api-openapi.yml
  format: yaml
  label: esimker Reseller API
  slug: esimker-com-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-reseller-api-openapi.yml
- filename: esimker-com-seo-api-openapi.yml
  format: yaml
  label: esimker Seo API
  slug: esimker-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-seo-api-openapi.yml
- filename: esimker-com-support-api-openapi.yml
  format: yaml
  label: esimker Support API
  slug: esimker-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-support-api-openapi.yml
- filename: esimker-com-telegram-api-openapi.yml
  format: yaml
  label: esimker Telegram API
  slug: esimker-com-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-telegram-api-openapi.yml
- filename: esimker-com-topups-api-openapi.yml
  format: yaml
  label: esimker Topups API
  slug: esimker-com-topups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-topups-api-openapi.yml
- filename: esimker-com-wallet-api-openapi.yml
  format: yaml
  label: esimker Wallet API
  slug: esimker-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-wallet-api-openapi.yml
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
  domain: esimker.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 07:02:34 2027 GMT
  host: esimker.com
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
name: esimker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for esimker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: esimker
provider_slug: esimker-com
slug: esimker-com-domain-security
source_filename: esimker-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: esimker.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:02:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: esimker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esimker-com/security/esimker-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Mobile
- eSIM
- Prepaid
- International
---

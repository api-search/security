---
api_specs:
- filename: shopback-account-linking-api-openapi.yml
  format: yaml
  label: ShopBack Account Linking API
  slug: shopback-account-linking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopback/openapi/shopback-account-linking-api-openapi.yml
- filename: shopback-authentication-api-openapi.yml
  format: yaml
  label: ShopBack Authentication API
  slug: shopback-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopback/openapi/shopback-authentication-api-openapi.yml
- filename: shopback-notification-api-openapi.yml
  format: yaml
  label: ShopBack Notification API
  slug: shopback-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopback/openapi/shopback-notification-api-openapi.yml
- filename: shopback-orders-api-openapi.yml
  format: yaml
  label: ShopBack Orders API
  slug: shopback-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopback/openapi/shopback-orders-api-openapi.yml
- filename: shopback-pre-auth-api-openapi.yml
  format: yaml
  label: ShopBack Pre Auth API
  slug: shopback-pre-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopback/openapi/shopback-pre-auth-api-openapi.yml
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
  domain: shopback.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hoolah.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 07:28:20 2027 GMT
  host: www.shopback.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:49:02 2027 GMT
  host: docs.shopback.com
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
- cert_expires: Feb 21 10:35:49 2027 GMT
  host: prod-merchant-service.hoolah.co
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ShopBack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShopBack, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ShopBack
provider_slug: shopback
slug: shopback-domain-security
source_filename: shopback-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shopback.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:28:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.shopback.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:49:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod-merchant-service.hoolah.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:35:49 2027 GMT\n  hsts: null\ndomains:\n- domain: shopback.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hoolah.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopback/security/shopback-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Cashback
- Rewards
- Loyalty
- E-Commerce
- Buy Now Pay Later
- Point-of-Sale
- Checkout
- Singapore
---

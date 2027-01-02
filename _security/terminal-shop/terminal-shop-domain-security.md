---
api_specs:
- filename: terminal-shop-address-api-openapi.yml
  format: yaml
  label: Terminal Address API
  slug: terminal-shop-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-address-api-openapi.yml
- filename: terminal-shop-app-api-openapi.yml
  format: yaml
  label: Terminal App API
  slug: terminal-shop-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-app-api-openapi.yml
- filename: terminal-shop-card-api-openapi.yml
  format: yaml
  label: Terminal Card API
  slug: terminal-shop-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-card-api-openapi.yml
- filename: terminal-shop-cart-api-openapi.yml
  format: yaml
  label: Terminal Cart API
  slug: terminal-shop-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-cart-api-openapi.yml
- filename: terminal-shop-email-api-openapi.yml
  format: yaml
  label: Terminal Email API
  slug: terminal-shop-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-email-api-openapi.yml
- filename: terminal-shop-order-api-openapi.yml
  format: yaml
  label: Terminal Order API
  slug: terminal-shop-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-order-api-openapi.yml
- filename: terminal-shop-product-api-openapi.yml
  format: yaml
  label: Terminal Product API
  slug: terminal-shop-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-product-api-openapi.yml
- filename: terminal-shop-profile-api-openapi.yml
  format: yaml
  label: Terminal Profile API
  slug: terminal-shop-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-profile-api-openapi.yml
- filename: terminal-shop-subscription-api-openapi.yml
  format: yaml
  label: Terminal Subscription API
  slug: terminal-shop-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-subscription-api-openapi.yml
- filename: terminal-shop-token-api-openapi.yml
  format: yaml
  label: Terminal Token API
  slug: terminal-shop-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-token-api-openapi.yml
- filename: terminal-shop-view-api-openapi.yml
  format: yaml
  label: Terminal View API
  slug: terminal-shop-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-shop/openapi/terminal-shop-view-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: terminal.shop
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: www.terminal.shop
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.terminal.shop
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.dev.terminal.shop
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Terminal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terminal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Terminal
provider_slug: terminal-shop
slug: terminal-shop-domain-security
source_filename: terminal-shop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.terminal.shop\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: false\n- host: api.terminal.shop\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\n- host: api.dev.terminal.shop\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: terminal.shop\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\
  \n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terminal-shop/security/terminal-shop-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Coffee
- E-Commerce
- Developers
- SSH
- Ordering
---

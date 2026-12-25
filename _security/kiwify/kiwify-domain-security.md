---
api_specs:
- filename: kiwify-account-api-openapi.yml
  format: yaml
  label: Kiwify Account API
  slug: kiwify-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-account-api-openapi.yml
- filename: kiwify-affiliados-api-openapi.yml
  format: yaml
  label: Kiwify Affiliados API
  slug: kiwify-affiliados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-affiliados-api-openapi.yml
- filename: kiwify-autenticacao-api-openapi.yml
  format: yaml
  label: Kiwify Autenticação API
  slug: kiwify-autenticacao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-autenticacao-api-openapi.yml
- filename: kiwify-boleto-payments-api-openapi.yml
  format: yaml
  label: Kiwify Boleto Payments API
  slug: kiwify-boleto-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-boleto-payments-api-openapi.yml
- filename: kiwify-conta-api-openapi.yml
  format: yaml
  label: Kiwify Conta API
  slug: kiwify-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-conta-api-openapi.yml
- filename: kiwify-eventos-api-openapi.yml
  format: yaml
  label: Kiwify Eventos API
  slug: kiwify-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-eventos-api-openapi.yml
- filename: kiwify-financeiro-api-openapi.yml
  format: yaml
  label: Kiwify Financeiro API
  slug: kiwify-financeiro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-financeiro-api-openapi.yml
- filename: kiwify-med-incoming-infractions-api-openapi.yml
  format: yaml
  label: Kiwify MED Incoming Infractions API
  slug: kiwify-med-incoming-infractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-incoming-infractions-api-openapi.yml
- filename: kiwify-med-outgoing-disputes-api-openapi.yml
  format: yaml
  label: Kiwify MED Outgoing Disputes API
  slug: kiwify-med-outgoing-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-outgoing-disputes-api-openapi.yml
- filename: kiwify-parcelado-api-openapi.yml
  format: yaml
  label: Kiwify Parcelado API
  slug: kiwify-parcelado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-parcelado-api-openapi.yml
- filename: kiwify-pix-api-openapi.yml
  format: yaml
  label: Kiwify PIX API
  slug: kiwify-pix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-api-openapi.yml
- filename: kiwify-pix-qr-codes-api-openapi.yml
  format: yaml
  label: Kiwify PIX QR Codes API
  slug: kiwify-pix-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-qr-codes-api-openapi.yml
- filename: kiwify-pix-refunds-api-openapi.yml
  format: yaml
  label: Kiwify PIX Refunds API
  slug: kiwify-pix-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-refunds-api-openapi.yml
- filename: kiwify-produtos-api-openapi.yml
  format: yaml
  label: Kiwify Produtos API
  slug: kiwify-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-produtos-api-openapi.yml
- filename: kiwify-transactions-api-openapi.yml
  format: yaml
  label: Kiwify Transactions API
  slug: kiwify-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-transactions-api-openapi.yml
- filename: kiwify-vendas-api-openapi.yml
  format: yaml
  label: Kiwify Vendas API
  slug: kiwify-vendas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-vendas-api-openapi.yml
- filename: kiwify-webhooks-api-openapi.yml
  format: yaml
  label: Kiwify Webhooks API
  slug: kiwify-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kiwify.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - notion
hosts:
- cert_expires: Feb 23 15:03:08 2027 GMT
  host: kiwify.com.br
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kiwify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kiwify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kiwify
provider_slug: kiwify
slug: kiwify-domain-security
source_filename: kiwify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kiwify.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:03:08 2027 GMT\n  hsts: false\ndomains:\n- domain: kiwify.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kiwify/security/kiwify-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Creator Economy
- Online Courses
- Digital Products
- Payments
- Checkout
- E-Commerce
- Brazil
- MCP
- Webhooks
---

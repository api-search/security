---
api_specs:
- filename: coronium-io-account-api-openapi.yml
  format: yaml
  label: Coronium Account API
  slug: coronium-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-account-api-openapi.yml
- filename: coronium-io-authentication-api-openapi.yml
  format: yaml
  label: Coronium Authentication API
  slug: coronium-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-authentication-api-openapi.yml
- filename: coronium-io-coupons-api-openapi.yml
  format: yaml
  label: Coronium Coupons API
  slug: coronium-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-coupons-api-openapi.yml
- filename: coronium-io-modem-actions-api-openapi.yml
  format: yaml
  label: Coronium Modem Actions API
  slug: coronium-io-modem-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-modem-actions-api-openapi.yml
- filename: coronium-io-payments-api-openapi.yml
  format: yaml
  label: Coronium Payments API
  slug: coronium-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-payments-api-openapi.yml
- filename: coronium-io-pool-gateway-api-openapi.yml
  format: yaml
  label: Coronium Pool Gateway API
  slug: coronium-io-pool-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-pool-gateway-api-openapi.yml
- filename: coronium-io-support-tickets-api-openapi.yml
  format: yaml
  label: Coronium Support Tickets API
  slug: coronium-io-support-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-support-tickets-api-openapi.yml
- filename: coronium-io-tariffs-api-openapi.yml
  format: yaml
  label: Coronium Tariffs API
  slug: coronium-io-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-tariffs-api-openapi.yml
- filename: coronium-io-wallet-auth-api-openapi.yml
  format: yaml
  label: Coronium Wallet Auth API
  slug: coronium-io-wallet-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-wallet-auth-api-openapi.yml
- filename: coronium-io-webhooks-api-openapi.yml
  format: yaml
  label: Coronium Webhooks API
  slug: coronium-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-webhooks-api-openapi.yml
- filename: coronium-io-x402-api-openapi.yml
  format: yaml
  label: Coronium X402 API
  slug: coronium-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-x402-api-openapi.yml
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
  domain: coronium.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 11 21:21:37 2027 GMT
  host: coronium.io
  hsts: true
  hsts_max_age: 63072000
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
name: Coronium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coronium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Coronium
provider_slug: coronium-io
slug: coronium-io-domain-security
source_filename: coronium-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coronium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:21:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: coronium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coronium-io/security/coronium-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile Proxies
- Proxies
- 4G
- 5G
- Web Scraping
- AI Agents
- MCP
- Payments
- x402
---

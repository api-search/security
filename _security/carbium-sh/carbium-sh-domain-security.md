---
api_specs:
- filename: carbium-sh-postman-collection.json
  format: json
  label: Carbium Services JSON-RPC
  slug: carbium-services-json-rpc
  spec_type: Postman
  url: https://artifacts.apis.io/carbium-sh/postman/carbium-sh-postman-collection.json
- filename: carbium-sh-account-api-openapi.yml
  format: yaml
  label: Carbium Account API
  slug: carbium-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-account-api-openapi.yml
- filename: carbium-sh-api-key-api-openapi.yml
  format: yaml
  label: Carbium Api Key API
  slug: carbium-sh-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-api-key-api-openapi.yml
- filename: carbium-sh-auth-api-openapi.yml
  format: yaml
  label: Carbium Auth API
  slug: carbium-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-auth-api-openapi.yml
- filename: carbium-sh-balance-api-openapi.yml
  format: yaml
  label: Carbium Balance API
  slug: carbium-sh-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-balance-api-openapi.yml
- filename: carbium-sh-billing-api-openapi.yml
  format: yaml
  label: Carbium Billing API
  slug: carbium-sh-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-billing-api-openapi.yml
- filename: carbium-sh-invoices-api-openapi.yml
  format: yaml
  label: Carbium Invoices API
  slug: carbium-sh-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-invoices-api-openapi.yml
- filename: carbium-sh-keys-api-openapi.yml
  format: yaml
  label: Carbium Keys API
  slug: carbium-sh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-keys-api-openapi.yml
- filename: carbium-sh-login-api-openapi.yml
  format: yaml
  label: Carbium Login API
  slug: carbium-sh-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-login-api-openapi.yml
- filename: carbium-sh-logout-api-openapi.yml
  format: yaml
  label: Carbium Logout API
  slug: carbium-sh-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-logout-api-openapi.yml
- filename: carbium-sh-modules-api-openapi.yml
  format: yaml
  label: Carbium Modules API
  slug: carbium-sh-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-modules-api-openapi.yml
- filename: carbium-sh-payments-api-openapi.yml
  format: yaml
  label: Carbium Payments API
  slug: carbium-sh-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-payments-api-openapi.yml
- filename: carbium-sh-plans-api-openapi.yml
  format: yaml
  label: Carbium Plans API
  slug: carbium-sh-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-plans-api-openapi.yml
- filename: carbium-sh-signup-api-openapi.yml
  format: yaml
  label: Carbium Signup API
  slug: carbium-sh-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-signup-api-openapi.yml
- filename: carbium-sh-terms-api-openapi.yml
  format: yaml
  label: Carbium Terms API
  slug: carbium-sh-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-terms-api-openapi.yml
- filename: carbium-sh-usage-api-openapi.yml
  format: yaml
  label: Carbium Usage API
  slug: carbium-sh-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-usage-api-openapi.yml
- filename: carbium-sh-webhooks-api-openapi.yml
  format: yaml
  label: Carbium Webhooks API
  slug: carbium-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-webhooks-api-openapi.yml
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
  domain: carbium.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 22:19:09 2027 GMT
  host: carbium.sh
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
name: Carbium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carbium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Carbium
provider_slug: carbium-sh
slug: carbium-sh-domain-security
source_filename: carbium-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carbium.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:19:09 2027 GMT\n  hsts: false\ndomains:\n- domain: carbium.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carbium-sh/security/carbium-sh-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Blockchain
- Solana
- JSON-RPC
- Web3
- Cryptocurrency
- WebSocket
- gRPC
- Webhook
- Developer Tools
- Infrastructure
---

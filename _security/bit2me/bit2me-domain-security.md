---
api_specs:
- filename: bit2me-account-api-openapi.yml
  format: yaml
  label: Bit2Me Account API
  slug: bit2me-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-account-api-openapi.yml
- filename: bit2me-account-deprecated-methods-api-openapi.yml
  format: yaml
  label: Bit2Me Account Deprecated Methods API
  slug: bit2me-account-deprecated-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-account-deprecated-methods-api-openapi.yml
- filename: bit2me-auth-api-openapi.yml
  format: yaml
  label: Bit2Me Auth API
  slug: bit2me-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-auth-api-openapi.yml
- filename: bit2me-blockchain-manager-api-openapi.yml
  format: yaml
  label: Bit2Me Blockchain Manager API
  slug: bit2me-blockchain-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-blockchain-manager-api-openapi.yml
- filename: bit2me-brokerage-api-openapi.yml
  format: yaml
  label: Bit2Me Brokerage API
  slug: bit2me-brokerage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-brokerage-api-openapi.yml
- filename: bit2me-compliance-api-openapi.yml
  format: yaml
  label: Bit2Me Compliance API
  slug: bit2me-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-compliance-api-openapi.yml
- filename: bit2me-currency-api-openapi.yml
  format: yaml
  label: Bit2Me Currency API
  slug: bit2me-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-currency-api-openapi.yml
- filename: bit2me-earn-api-openapi.yml
  format: yaml
  label: Bit2Me Earn API
  slug: bit2me-earn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-earn-api-openapi.yml
- filename: bit2me-loan-api-openapi.yml
  format: yaml
  label: Bit2Me Loan API
  slug: bit2me-loan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-loan-api-openapi.yml
- filename: bit2me-misc-api-openapi.yml
  format: yaml
  label: Bit2Me Misc API
  slug: bit2me-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-misc-api-openapi.yml
- filename: bit2me-pay-api-openapi.yml
  format: yaml
  label: Bit2Me Pay API
  slug: bit2me-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-pay-api-openapi.yml
- filename: bit2me-teller-api-openapi.yml
  format: yaml
  label: Bit2Me Teller API
  slug: bit2me-teller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-teller-api-openapi.yml
- filename: bit2me-trading-api-openapi.yml
  format: yaml
  label: Bit2Me Trading API
  slug: bit2me-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-trading-api-openapi.yml
- filename: bit2me-verifier-api-openapi.yml
  format: yaml
  label: Bit2Me Verifier API
  slug: bit2me-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-verifier-api-openapi.yml
- filename: bit2me-verifier-deprecated-methods-api-openapi.yml
  format: yaml
  label: Bit2Me Verifier Deprecated Methods API
  slug: bit2me-verifier-deprecated-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-verifier-deprecated-methods-api-openapi.yml
- filename: bit2me-wallet-api-openapi.yml
  format: yaml
  label: Bit2Me Wallet API
  slug: bit2me-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bit2me/openapi/bit2me-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: bit2me.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb 12 03:21:22 2027 GMT
  host: bit2me.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 03:21:22 2027 GMT
  host: api.bit2me.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 03:21:22 2027 GMT
  host: gateway.bit2me.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bit2Me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bit2Me, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bit2Me
provider_slug: bit2me
slug: bit2me-domain-security
source_filename: bit2me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bit2me.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:21:22 2027 GMT\n  hsts: null\n- host: api.bit2me.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:21:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.bit2me.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:21:22 2027 GMT\n  hsts: null\ndomains:\n- domain: bit2me.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bit2me/security/bit2me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Fintech
- Exchange
- Payments
---

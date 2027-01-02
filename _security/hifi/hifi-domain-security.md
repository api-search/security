---
api_specs:
- filename: hifi-account-api-openapi.yml
  format: yaml
  label: Hifi Account API
  slug: hifi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-account-api-openapi.yml
- filename: hifi-common-api-openapi.yml
  format: yaml
  label: Hifi Common API
  slug: hifi-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-common-api-openapi.yml
- filename: hifi-cross-chain-bridge-api-openapi.yml
  format: yaml
  label: Hifi Cross-Chain Bridge API
  slug: hifi-cross-chain-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-cross-chain-bridge-api-openapi.yml
- filename: hifi-crypto-transfer-api-openapi.yml
  format: yaml
  label: Hifi Crypto Transfer API
  slug: hifi-crypto-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-crypto-transfer-api-openapi.yml
- filename: hifi-file-api-openapi.yml
  format: yaml
  label: Hifi File API
  slug: hifi-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-file-api-openapi.yml
- filename: hifi-kyc-api-openapi.yml
  format: yaml
  label: Hifi Kyc API
  slug: hifi-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-kyc-api-openapi.yml
- filename: hifi-offramp-api-openapi.yml
  format: yaml
  label: Hifi Offramp API
  slug: hifi-offramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-offramp-api-openapi.yml
- filename: hifi-onramp-api-openapi.yml
  format: yaml
  label: Hifi Onramp API
  slug: hifi-onramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-onramp-api-openapi.yml
- filename: hifi-reporting-api-openapi.yml
  format: yaml
  label: Hifi Reporting API
  slug: hifi-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-reporting-api-openapi.yml
- filename: hifi-settlement-rules-api-openapi.yml
  format: yaml
  label: Hifi Settlement Rules API
  slug: hifi-settlement-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-settlement-rules-api-openapi.yml
- filename: hifi-token-swap-api-openapi.yml
  format: yaml
  label: Hifi Token Swap API
  slug: hifi-token-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-token-swap-api-openapi.yml
- filename: hifi-transfer-approvals-api-openapi.yml
  format: yaml
  label: Hifi Transfer Approvals API
  slug: hifi-transfer-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-transfer-approvals-api-openapi.yml
- filename: hifi-user-api-openapi.yml
  format: yaml
  label: Hifi User API
  slug: hifi-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-user-api-openapi.yml
- filename: hifi-virtual-account-api-openapi.yml
  format: yaml
  label: Hifi Virtual Account API
  slug: hifi-virtual-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-virtual-account-api-openapi.yml
- filename: hifi-wallet-api-openapi.yml
  format: yaml
  label: Hifi Wallet API
  slug: hifi-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-wallet-api-openapi.yml
- filename: hifi-canton-offers-api-openapi.yml
  format: yaml
  label: Hifi Canton Offers API
  slug: hifi-canton-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-canton-offers-api-openapi.yml
- filename: hifi-external-account-api-openapi.yml
  format: yaml
  label: Hifi External Account API
  slug: hifi-external-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-external-account-api-openapi.yml
- filename: hifi-orchestration-address-api-openapi.yml
  format: yaml
  label: Hifi Orchestration Address API
  slug: hifi-orchestration-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-orchestration-address-api-openapi.yml
- filename: hifi-rfi-api-openapi.yml
  format: yaml
  label: Hifi RFI API
  slug: hifi-rfi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-rfi-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hifi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hifibridge.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  2 02:59:34 2027 GMT
  host: hifi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 22:05:16 2027 GMT
  host: docs.hifi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 18:33:36 2027 GMT
  host: production.hifibridge.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hifi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hifi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hifi
provider_slug: hifi
slug: hifi-domain-security
source_filename: hifi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hifi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:59:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.hifi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:05:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: production.hifibridge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:33:36 2027 GMT\n  hsts: null\ndomains:\n- domain: hifi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hifibridge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hifi/security/hifi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Stablecoins
- Payments
- Money Movement
- On-Ramp
- Off-Ramp
- Cryptocurrency
- Fintech
- KYC
- Virtual Accounts
- Cross-Chain
- Financial Infrastructure
---

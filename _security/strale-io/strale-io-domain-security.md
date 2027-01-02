---
api_specs:
- filename: strale-io-audit-api-openapi.yml
  format: yaml
  label: Strale Audit API
  slug: strale-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-audit-api-openapi.yml
- filename: strale-io-auth-api-openapi.yml
  format: yaml
  label: Strale Auth API
  slug: strale-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-auth-api-openapi.yml
- filename: strale-io-capabilities-api-openapi.yml
  format: yaml
  label: Strale Capabilities API
  slug: strale-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-capabilities-api-openapi.yml
- filename: strale-io-demand-signals-api-openapi.yml
  format: yaml
  label: Strale Demand Signals API
  slug: strale-io-demand-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-demand-signals-api-openapi.yml
- filename: strale-io-discovery-api-openapi.yml
  format: yaml
  label: Strale Discovery API
  slug: strale-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-discovery-api-openapi.yml
- filename: strale-io-platform-api-openapi.yml
  format: yaml
  label: Strale Platform API
  slug: strale-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-platform-api-openapi.yml
- filename: strale-io-public-api-openapi.yml
  format: yaml
  label: Strale Public API
  slug: strale-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-public-api-openapi.yml
- filename: strale-io-signup-api-openapi.yml
  format: yaml
  label: Strale Signup API
  slug: strale-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-signup-api-openapi.yml
- filename: strale-io-solutions-api-openapi.yml
  format: yaml
  label: Strale Solutions API
  slug: strale-io-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-solutions-api-openapi.yml
- filename: strale-io-suggest-api-openapi.yml
  format: yaml
  label: Strale Suggest API
  slug: strale-io-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-suggest-api-openapi.yml
- filename: strale-io-transactions-api-openapi.yml
  format: yaml
  label: Strale Transactions API
  slug: strale-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-transactions-api-openapi.yml
- filename: strale-io-trust-api-openapi.yml
  format: yaml
  label: Strale Trust API
  slug: strale-io-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-trust-api-openapi.yml
- filename: strale-io-wallet-api-openapi.yml
  format: yaml
  label: Strale Wallet API
  slug: strale-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-wallet-api-openapi.yml
- filename: strale-io-web3-assurance-api-openapi.yml
  format: yaml
  label: Strale Web3 Assurance API
  slug: strale-io-web3-assurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-web3-assurance-api-openapi.yml
- filename: strale-io-x402-api-openapi.yml
  format: yaml
  label: Strale X402 API
  slug: strale-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strale-io/openapi/strale-io-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: strale.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 20:25:54 2027 GMT
  host: strale.io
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
name: Strale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strale, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Strale
provider_slug: strale-io
slug: strale-io-domain-security
source_filename: strale-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: strale.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 20:25:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: strale.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strale-io/security/strale-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Tools
- Payments
- Integration
---

---
api_specs:
- filename: netts-io-account-api-openapi.yml
  format: yaml
  label: Netts Account API
  slug: netts-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-account-api-openapi.yml
- filename: netts-io-aml-api-openapi.yml
  format: yaml
  label: Netts AML API
  slug: netts-io-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-aml-api-openapi.yml
- filename: netts-io-balances-api-openapi.yml
  format: yaml
  label: Netts Balances API
  slug: netts-io-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-balances-api-openapi.yml
- filename: netts-io-bandwidth-api-openapi.yml
  format: yaml
  label: Netts Bandwidth API
  slug: netts-io-bandwidth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-bandwidth-api-openapi.yml
- filename: netts-io-energy-api-openapi.yml
  format: yaml
  label: Netts Energy API
  slug: netts-io-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-energy-api-openapi.yml
- filename: netts-io-host-mode-api-openapi.yml
  format: yaml
  label: Netts Host Mode API
  slug: netts-io-host-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-host-mode-api-openapi.yml
- filename: netts-io-postpaid-api-openapi.yml
  format: yaml
  label: Netts Postpaid API
  slug: netts-io-postpaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-postpaid-api-openapi.yml
- filename: netts-io-pricing-api-openapi.yml
  format: yaml
  label: Netts Pricing API
  slug: netts-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-pricing-api-openapi.yml
- filename: netts-io-reports-api-openapi.yml
  format: yaml
  label: Netts Reports API
  slug: netts-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-reports-api-openapi.yml
- filename: netts-io-sub-users-api-openapi.yml
  format: yaml
  label: Netts Sub Users API
  slug: netts-io-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-sub-users-api-openapi.yml
- filename: netts-io-usdt-api-openapi.yml
  format: yaml
  label: Netts USDT API
  slug: netts-io-usdt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-usdt-api-openapi.yml
- filename: netts-io-webhooks-api-openapi.yml
  format: yaml
  label: Netts Webhooks API
  slug: netts-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: netts.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 03:02:03 2027 GMT
  host: netts.io
  hsts: true
  hsts_max_age: 15552000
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
name: Netts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Netts
provider_slug: netts-io
slug: netts-io-domain-security
source_filename: netts-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netts.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 03:02:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: netts.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netts-io/security/netts-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- TRON
- Blockchain
- Cryptocurrency
- Energy Rental
- USDT
- AML
- Compliance
- MCP
---

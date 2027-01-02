---
api_specs:
- filename: asterpay-io-ai-api-openapi.yml
  format: yaml
  label: AsterPay AI API
  slug: asterpay-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-ai-api-openapi.yml
- filename: asterpay-io-crypto-api-openapi.yml
  format: yaml
  label: AsterPay Crypto API
  slug: asterpay-io-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-crypto-api-openapi.yml
- filename: asterpay-io-data-api-openapi.yml
  format: yaml
  label: AsterPay Data API
  slug: asterpay-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-data-api-openapi.yml
- filename: asterpay-io-discovery-api-openapi.yml
  format: yaml
  label: AsterPay Discovery API
  slug: asterpay-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-discovery-api-openapi.yml
- filename: asterpay-io-market-api-openapi.yml
  format: yaml
  label: AsterPay Market API
  slug: asterpay-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-market-api-openapi.yml
- filename: asterpay-io-sessions-api-openapi.yml
  format: yaml
  label: AsterPay Sessions API
  slug: asterpay-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-sessions-api-openapi.yml
- filename: asterpay-io-settlement-api-openapi.yml
  format: yaml
  label: AsterPay Settlement API
  slug: asterpay-io-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-settlement-api-openapi.yml
- filename: asterpay-io-trust-api-openapi.yml
  format: yaml
  label: AsterPay Trust API
  slug: asterpay-io-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-trust-api-openapi.yml
- filename: asterpay-io-utility-api-openapi.yml
  format: yaml
  label: AsterPay Utility API
  slug: asterpay-io-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterpay-io/openapi/asterpay-io-utility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: asterpay.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 12 22:53:57 2027 GMT
  host: asterpay.io
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 13 15:52:37 2027 GMT
  host: x402.asterpay.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AsterPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AsterPay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AsterPay
provider_slug: asterpay-io
slug: asterpay-io-domain-security
source_filename: asterpay-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: asterpay.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:53:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: x402.asterpay.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:52:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: asterpay.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asterpay-io/security/asterpay-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Fintech
- Artificial Intelligence
- EUR
- Settlement
---

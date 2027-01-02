---
api_specs:
- filename: bitpowr-technologies-inc-account-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Account API
  slug: bitpowr-technologies-inc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-account-api-openapi.yml
- filename: bitpowr-technologies-inc-address-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Address API
  slug: bitpowr-technologies-inc-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-address-api-openapi.yml
- filename: bitpowr-technologies-inc-assets-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Assets API
  slug: bitpowr-technologies-inc-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-assets-api-openapi.yml
- filename: bitpowr-technologies-inc-customer-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Customer API
  slug: bitpowr-technologies-inc-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-customer-api-openapi.yml
- filename: bitpowr-technologies-inc-market-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Market API
  slug: bitpowr-technologies-inc-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-market-api-openapi.yml
- filename: bitpowr-technologies-inc-others-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Others API
  slug: bitpowr-technologies-inc-others-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-others-api-openapi.yml
- filename: bitpowr-technologies-inc-staking-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Staking API
  slug: bitpowr-technologies-inc-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-staking-api-openapi.yml
- filename: bitpowr-technologies-inc-swap-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Swap API
  slug: bitpowr-technologies-inc-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-swap-api-openapi.yml
- filename: bitpowr-technologies-inc-transaction-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Transaction API
  slug: bitpowr-technologies-inc-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-transaction-api-openapi.yml
- filename: bitpowr-technologies-inc-utils-api-openapi.yml
  format: yaml
  label: BitPowr Technologies, Inc. Utils API
  slug: bitpowr-technologies-inc-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpowr-technologies-inc/openapi/bitpowr-technologies-inc-utils-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitpowr.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 13:01:26 2027 GMT
  host: bitpowr.com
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
- cert_expires: Feb 16 06:03:58 2027 GMT
  host: docs.bitpowr.com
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
- cert_expires: Feb 11 13:01:26 2027 GMT
  host: developers.bitpowr.com
  hsts: true
  hsts_max_age: 63072000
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
name: BitPowr Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BitPowr Technologies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BitPowr Technologies
provider_slug: bitpowr-technologies-inc
slug: bitpowr-technologies-inc-domain-security
source_filename: bitpowr-technologies-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitpowr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:01:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bitpowr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 06:03:58 2027 GMT\n  hsts: null\n- host: developers.bitpowr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:01:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bitpowr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitpowr-technologies-inc/security/bitpowr-technologies-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Blockchain
- Digital Assets
- Wallet Infrastructure
- Wallet as a Service
- Custody
- Treasury Management
- Tokenization
- Compliance
- Web3
- Payments
---

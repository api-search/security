---
api_specs:
- filename: modernfi-accounts-api-openapi.yml
  format: yaml
  label: ModernFi Accounts API
  slug: modernfi-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernfi/openapi/modernfi-accounts-api-openapi.yml
- filename: modernfi-auth-api-openapi.yml
  format: yaml
  label: ModernFi Auth API
  slug: modernfi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernfi/openapi/modernfi-auth-api-openapi.yml
- filename: modernfi-custombenchmarks-api-openapi.yml
  format: yaml
  label: ModernFi Custom Benchmarks API
  slug: modernfi-custombenchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernfi/openapi/modernfi-custombenchmarks-api-openapi.yml
- filename: modernfi-depositors-api-openapi.yml
  format: yaml
  label: ModernFi Depositors API
  slug: modernfi-depositors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernfi/openapi/modernfi-depositors-api-openapi.yml
- filename: modernfi-files-api-openapi.yml
  format: yaml
  label: ModernFi Files API
  slug: modernfi-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernfi/openapi/modernfi-files-api-openapi.yml
- filename: modernfi-pricinggroups-api-openapi.yml
  format: yaml
  label: ModernFi Pricing Groups API
  slug: modernfi-pricinggroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernfi/openapi/modernfi-pricinggroups-api-openapi.yml
- filename: modernfi-transactions-api-openapi.yml
  format: yaml
  label: ModernFi Transactions API
  slug: modernfi-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernfi/openapi/modernfi-transactions-api-openapi.yml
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
  domain: modernfi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  5 04:22:44 2027 GMT
  host: www.modernfi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 16:35:14 2027 GMT
  host: docs.modernfi.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jun 27 08:11:56 2027 GMT
  host: api.modernfi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ModernFi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ModernFi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ModernFi
provider_slug: modernfi
slug: modernfi-domain-security
source_filename: modernfi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.modernfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:22:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.modernfi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 16:35:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.modernfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 08:11:56 2027 GMT\n  hsts: null\ndomains:\n- domain: modernfi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modernfi/security/modernfi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Banking
- Deposits
- Fintech
- Credit Union
- Financial Services
- Deposit Network
- Treasury
---

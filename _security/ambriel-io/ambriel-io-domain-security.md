---
api_specs:
- filename: ambriel-io-aml-api-openapi.yml
  format: yaml
  label: Ambriel Aml API
  slug: ambriel-io-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-aml-api-openapi.yml
- filename: ambriel-io-fraud-api-openapi.yml
  format: yaml
  label: Ambriel Fraud API
  slug: ambriel-io-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-fraud-api-openapi.yml
- filename: ambriel-io-kyb-api-openapi.yml
  format: yaml
  label: Ambriel Kyb API
  slug: ambriel-io-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyb-api-openapi.yml
- filename: ambriel-io-kyc-api-openapi.yml
  format: yaml
  label: Ambriel Kyc API
  slug: ambriel-io-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyc-api-openapi.yml
- filename: ambriel-io-lookup-api-api-openapi.yml
  format: yaml
  label: Ambriel Lookup API
  slug: ambriel-io-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-lookup-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ambriel.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 00:31:30 2027 GMT
  host: ambriel.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ambriel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ambriel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ambriel
provider_slug: ambriel-io
slug: ambriel-io-domain-security
source_filename: ambriel-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ambriel.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:31:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ambriel.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ambriel-io/security/ambriel-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Fraud Prevention
- AML
- KYC
- KYB
- Identity Verification
- Compliance
- Sanctions Screening
- MCP
---

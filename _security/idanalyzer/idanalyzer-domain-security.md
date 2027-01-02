---
api_specs:
- filename: idanalyzer-account-api-openapi.yml
  format: yaml
  label: ID Analyzer Account API
  slug: idanalyzer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-account-api-openapi.yml
- filename: idanalyzer-aml-api-openapi.yml
  format: yaml
  label: ID Analyzer AML API
  slug: idanalyzer-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-aml-api-openapi.yml
- filename: idanalyzer-biometric-api-openapi.yml
  format: yaml
  label: ID Analyzer Biometric API
  slug: idanalyzer-biometric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-biometric-api-openapi.yml
- filename: idanalyzer-contract-api-openapi.yml
  format: yaml
  label: ID Analyzer Contract API
  slug: idanalyzer-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-contract-api-openapi.yml
- filename: idanalyzer-docupass-api-openapi.yml
  format: yaml
  label: ID Analyzer Docupass API
  slug: idanalyzer-docupass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-docupass-api-openapi.yml
- filename: idanalyzer-profile-api-openapi.yml
  format: yaml
  label: ID Analyzer Profile API
  slug: idanalyzer-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-profile-api-openapi.yml
- filename: idanalyzer-scanner-api-openapi.yml
  format: yaml
  label: ID Analyzer Scanner API
  slug: idanalyzer-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-scanner-api-openapi.yml
- filename: idanalyzer-transaction-api-openapi.yml
  format: yaml
  label: ID Analyzer Transaction API
  slug: idanalyzer-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-transaction-api-openapi.yml
- filename: idanalyzer-webhook-api-openapi.yml
  format: yaml
  label: ID Analyzer Webhook API
  slug: idanalyzer-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idanalyzer/openapi/idanalyzer-webhook-api-openapi.yml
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
  domain: idanalyzer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 12:37:30 2027 GMT
  host: www.idanalyzer.com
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
- cert_expires: Feb 25 08:00:53 2027 GMT
  host: developer.idanalyzer.com
  hsts: false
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
- cert_expires: Jan 29 12:37:30 2027 GMT
  host: api2.idanalyzer.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: ID Analyzer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ID Analyzer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ID Analyzer
provider_slug: idanalyzer
slug: idanalyzer-domain-security
source_filename: idanalyzer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.idanalyzer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:37:30 2027 GMT\n  hsts: false\n- host: developer.idanalyzer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:00:53 2027 GMT\n  hsts: false\n- host: api2.idanalyzer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:37:30 2027 GMT\n  hsts: null\ndomains:\n- domain: idanalyzer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/idanalyzer/security/idanalyzer-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity Verification
- KYC
- AML
- Document OCR
- Biometrics
- Face Matching
- Fraud Prevention
- Passport
- Driver License
- Liveness Detection
---

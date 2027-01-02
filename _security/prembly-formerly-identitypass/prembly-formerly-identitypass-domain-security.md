---
api_specs:
- filename: prembly-formerly-identitypass-aml-and-pep-screening-api-openapi.yml
  format: yaml
  label: Prembly AML and PEP Screening API
  slug: prembly-formerly-identitypass-aml-and-pep-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-aml-and-pep-screening-api-openapi.yml
- filename: prembly-formerly-identitypass-background-checks-api-openapi.yml
  format: yaml
  label: Prembly Background Checks API
  slug: prembly-formerly-identitypass-background-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-background-checks-api-openapi.yml
- filename: prembly-formerly-identitypass-customer-360-api-openapi.yml
  format: yaml
  label: Prembly Customer 360 API
  slug: prembly-formerly-identitypass-customer-360-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-customer-360-api-openapi.yml
- filename: prembly-formerly-identitypass-fraud-lens-api-openapi.yml
  format: yaml
  label: Prembly Fraud Lens API
  slug: prembly-formerly-identitypass-fraud-lens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-fraud-lens-api-openapi.yml
- filename: prembly-formerly-identitypass-identity-verification-api-openapi.yml
  format: yaml
  label: Prembly Identity Verification API
  slug: prembly-formerly-identitypass-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-identity-verification-api-openapi.yml
- filename: prembly-formerly-identitypass-sd-ks-and-plugins-api-openapi.yml
  format: yaml
  label: Prembly SD Ks and Plugins API
  slug: prembly-formerly-identitypass-sd-ks-and-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-sd-ks-and-plugins-api-openapi.yml
- filename: prembly-formerly-identitypass-transaction-screening-api-openapi.yml
  format: yaml
  label: Prembly Transaction Screening API
  slug: prembly-formerly-identitypass-transaction-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-transaction-screening-api-openapi.yml
- filename: prembly-formerly-identitypass-verification-logs-api-openapi.yml
  format: yaml
  label: Prembly Verification Logs API
  slug: prembly-formerly-identitypass-verification-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-verification-logs-api-openapi.yml
- filename: prembly-formerly-identitypass-wallet-api-openapi.yml
  format: yaml
  label: Prembly Wallet API
  slug: prembly-formerly-identitypass-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-wallet-api-openapi.yml
- filename: prembly-formerly-identitypass-workflows-api-openapi.yml
  format: yaml
  label: Prembly Workflows API
  slug: prembly-formerly-identitypass-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prembly-formerly-identitypass/openapi/prembly-formerly-identitypass-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prembly.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 28 15:16:08 2027 GMT
  host: prembly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prembly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prembly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prembly
provider_slug: prembly-formerly-identitypass
slug: prembly-formerly-identitypass-domain-security
source_filename: prembly-formerly-identitypass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prembly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:16:08 2027 GMT\n  hsts: false\ndomains:\n- domain: prembly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prembly-formerly-identitypass/security/prembly-formerly-identitypass-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Identity Verification
- KYC
- KYB
- AML
- Compliance
- Fraud Prevention
- Biometrics
- Background Checks
- Transaction Monitoring
- Africa
- MCP
---

---
api_specs:
- filename: partna-account-api-openapi.yml
  format: yaml
  label: Partna Account API
  slug: partna-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-account-api-openapi.yml
- filename: partna-admin-api-openapi.yml
  format: yaml
  label: Partna Admin API
  slug: partna-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-admin-api-openapi.yml
- filename: partna-bank-api-openapi.yml
  format: yaml
  label: Partna Bank API
  slug: partna-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-bank-api-openapi.yml
- filename: partna-discount-api-openapi.yml
  format: yaml
  label: Partna Discount API
  slug: partna-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-discount-api-openapi.yml
- filename: partna-kyc-api-openapi.yml
  format: yaml
  label: Partna KYC API
  slug: partna-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-kyc-api-openapi.yml
- filename: partna-mfa-api-openapi.yml
  format: yaml
  label: Partna MFA API
  slug: partna-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-mfa-api-openapi.yml
- filename: partna-mock-api-openapi.yml
  format: yaml
  label: Partna Mock API
  slug: partna-mock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-mock-api-openapi.yml
- filename: partna-pricing-api-openapi.yml
  format: yaml
  label: Partna Pricing API
  slug: partna-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-pricing-api-openapi.yml
- filename: partna-ramp-api-openapi.yml
  format: yaml
  label: Partna Ramp API
  slug: partna-ramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-ramp-api-openapi.yml
- filename: partna-rate-api-openapi.yml
  format: yaml
  label: Partna Rate API
  slug: partna-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-rate-api-openapi.yml
- filename: partna-state-api-openapi.yml
  format: yaml
  label: Partna State API
  slug: partna-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-state-api-openapi.yml
- filename: partna-supported-api-openapi.yml
  format: yaml
  label: Partna Supported API
  slug: partna-supported-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-supported-api-openapi.yml
- filename: partna-transfer-api-openapi.yml
  format: yaml
  label: Partna Transfer API
  slug: partna-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-transfer-api-openapi.yml
- filename: partna-user-api-openapi.yml
  format: yaml
  label: Partna User API
  slug: partna-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-user-api-openapi.yml
- filename: partna-users-api-openapi.yml
  format: yaml
  label: Partna Users API
  slug: partna-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-users-api-openapi.yml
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
  domain: getpartna.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 23:39:34 2027 GMT
  host: getpartna.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Partna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Partna, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Partna
provider_slug: partna
slug: partna-domain-security
source_filename: partna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getpartna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:39:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getpartna.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/partna/security/partna-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- On-Ramp
- Off-Ramp
- Cross-Border Payments
- Africa
- KYC
- Fintech
---

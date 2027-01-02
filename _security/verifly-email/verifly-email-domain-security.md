---
api_specs:
- filename: verifly-email-account-api-openapi.yml
  format: yaml
  label: verifly-email Account API
  slug: verifly-email-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-account-api-openapi.yml
- filename: verifly-email-billing-api-openapi.yml
  format: yaml
  label: verifly-email Billing API
  slug: verifly-email-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-billing-api-openapi.yml
- filename: verifly-email-clean-api-openapi.yml
  format: yaml
  label: verifly-email Clean API
  slug: verifly-email-clean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-clean-api-openapi.yml
- filename: verifly-email-extract-api-openapi.yml
  format: yaml
  label: verifly-email Extract API
  slug: verifly-email-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-extract-api-openapi.yml
- filename: verifly-email-files-api-openapi.yml
  format: yaml
  label: verifly-email Files API
  slug: verifly-email-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-files-api-openapi.yml
- filename: verifly-email-jobs-api-openapi.yml
  format: yaml
  label: verifly-email Jobs API
  slug: verifly-email-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-jobs-api-openapi.yml
- filename: verifly-email-list-cleaning-api-openapi.yml
  format: yaml
  label: verifly-email List Cleaning API
  slug: verifly-email-list-cleaning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-list-cleaning-api-openapi.yml
- filename: verifly-email-onboarding-api-openapi.yml
  format: yaml
  label: verifly-email Onboarding API
  slug: verifly-email-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-onboarding-api-openapi.yml
- filename: verifly-email-tools-api-openapi.yml
  format: yaml
  label: verifly-email Tools API
  slug: verifly-email-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-tools-api-openapi.yml
- filename: verifly-email-verification-api-openapi.yml
  format: yaml
  label: verifly-email Verification API
  slug: verifly-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-verification-api-openapi.yml
- filename: verifly-email-verify-api-openapi.yml
  format: yaml
  label: verifly-email Verify API
  slug: verifly-email-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verifly.email
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 09:51:41 2027 GMT
  host: verifly.email
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: verifly-email Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for verifly-email, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: verifly-email
provider_slug: verifly-email
slug: verifly-email-domain-security
source_filename: verifly-email-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifly.email\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:51:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: verifly.email\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifly-email/security/verifly-email-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- MCP
- Developer Tools
- Verification
- Company
---

---
api_specs:
- filename: balad-corp-apis-authentication-api-openapi.yml
  format: yaml
  label: BALAD CORP APIs/Authentication API
  slug: balad-corp-apis-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balad-corp/openapi/balad-corp-apis-authentication-api-openapi.yml
- filename: balad-corp-apis-core-balance-api-openapi.yml
  format: yaml
  label: BALAD CORP APIs/Core/Balance API
  slug: balad-corp-apis-core-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balad-corp/openapi/balad-corp-apis-core-balance-api-openapi.yml
- filename: balad-corp-apis-core-exchange-rate-api-openapi.yml
  format: yaml
  label: BALAD CORP APIs/Core/Exchange rate API
  slug: balad-corp-apis-core-exchange-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balad-corp/openapi/balad-corp-apis-core-exchange-rate-api-openapi.yml
- filename: balad-corp-apis-core-secrets-api-openapi.yml
  format: yaml
  label: BALAD CORP APIs/Core/Secrets API
  slug: balad-corp-apis-core-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balad-corp/openapi/balad-corp-apis-core-secrets-api-openapi.yml
- filename: balad-corp-apis-link-lookups-api-openapi.yml
  format: yaml
  label: BALAD CORP APIs/Link/Lookups API
  slug: balad-corp-apis-link-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balad-corp/openapi/balad-corp-apis-link-lookups-api-openapi.yml
- filename: balad-corp-apis-link-reconciliation-api-openapi.yml
  format: yaml
  label: BALAD CORP APIs/Link/Reconciliation API
  slug: balad-corp-apis-link-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balad-corp/openapi/balad-corp-apis-link-reconciliation-api-openapi.yml
- filename: balad-corp-apis-link-transactions-api-openapi.yml
  format: yaml
  label: BALAD CORP APIs/Link/Transactions API
  slug: balad-corp-apis-link-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balad-corp/openapi/balad-corp-apis-link-transactions-api-openapi.yml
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
  domain: balad.me
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: balad.tech
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 28 15:45:01 2027 GMT
  host: balad.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 00:03:18 2027 GMT
  host: developers.balad.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BALAD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BALAD, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BALAD
provider_slug: balad-corp
slug: balad-corp-domain-security
source_filename: balad-corp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: balad.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 15:45:01 2027 GMT\n  hsts: null\n- host: developers.balad.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:03:18 2027 GMT\n  hsts: false\ndomains:\n- domain: balad.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: balad.tech\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/balad-corp/security/balad-corp-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Payments
- Remittances
- Cross-Border Payments
- Fintech
- Egypt
- Payouts
- Money Transfer
- Banking
---

---
api_specs:
- filename: tpaga-otp-payments-openapi-generated.yml
  format: yaml
  label: Tpaga OTP Payments API
  slug: otp-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-otp-payments-openapi-generated.yml
- filename: tpaga-pos-payments-openapi-generated.yml
  format: yaml
  label: Tpaga POS Payments API v2
  slug: pos-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-pos-payments-openapi-generated.yml
- filename: tpaga-merchant-payments-openapi-generated.yml
  format: yaml
  label: Tpaga Merchant Payments API (Miniapps and Payment Links)
  slug: merchant-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-merchant-payments-openapi-generated.yml
- filename: tpaga-banking-openapi-generated.yml
  format: yaml
  label: Tpaga Banking APIs
  slug: banking-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-banking-openapi-generated.yml
- filename: tpaga-payments-openapi-generated.yml
  format: yaml
  label: Tpaga Payments APIs
  slug: payments-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-payments-openapi-generated.yml
- filename: tpaga-value-added-openapi-generated.yml
  format: yaml
  label: Tpaga Value-Added APIs
  slug: value-added-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-value-added-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tpaga.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  2 23:32:14 2027 GMT
  host: tpaga.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tpaga Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tpaga, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tpaga
provider_slug: tpaga
slug: tpaga-domain-security
source_filename: tpaga-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tpaga.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:32:14 2027 GMT\n  hsts: false\ndomains:\n- domain: tpaga.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tpaga/security/tpaga-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Digital Wallet
- Fintech
- Colombia
- Banking
- Disbursements
---

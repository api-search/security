---
api_specs:
- filename: api360-spl-national-address-openapi.yml
  format: yaml
  label: SPL National Address
  slug: spl-national-address
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-spl-national-address-openapi.yml
- filename: api360-mofeed-employment-services-openapi.yml
  format: yaml
  label: Mofeed Employment Services
  slug: mofeed-employment-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-mofeed-employment-services-openapi.yml
- filename: api360-real-estates-deeds-openapi.yml
  format: yaml
  label: Real Estates Deeds
  slug: real-estates-deeds
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-real-estates-deeds-openapi.yml
- filename: api360-mobile-number-verification-openapi.yml
  format: yaml
  label: Mobile number verification
  slug: mobile-number-verification
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-mobile-number-verification-openapi.yml
- filename: api360-power-of-attorney-openapi.yml
  format: yaml
  label: Power Of Attorney
  slug: power-of-attorney
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-power-of-attorney-openapi.yml
- filename: api360-elm-yakeen-digital-card-openapi.yml
  format: yaml
  label: Elm Yakeen Digital Card
  slug: elm-yakeen-digital-card
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-yakeen-digital-card-openapi.yml
- filename: api360-neotek-open-banking-openapi.yml
  format: yaml
  label: Neotek Open Banking
  slug: neotek-open-banking
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-neotek-open-banking-openapi.yml
- filename: api360-etimad-openapi.yml
  format: yaml
  label: Etimad
  slug: etimad
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-etimad-openapi.yml
- filename: api360-elm-nafath-openapi.yml
  format: yaml
  label: ELM - Nafath
  slug: elm-nafath
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-nafath-openapi.yml
- filename: api360-deewan-sms-openapi.yml
  format: yaml
  label: DEEWAN - SMS
  slug: deewan-sms
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-deewan-sms-openapi.yml
- filename: api360-sdaia-nafath-openapi.yml
  format: yaml
  label: SDAIA Nafath
  slug: sdaia-nafath
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-sdaia-nafath-openapi.yml
- filename: api360-commercial-registration-openapi.yml
  format: yaml
  label: Commercial Registration
  slug: commercial-registration
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-commercial-registration-openapi.yml
- filename: api360-yakeen-openapi.yml
  format: yaml
  label: Yakeen
  slug: yakeen
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-yakeen-openapi.yml
- filename: api360-article-of-association-company-contracts-services-openapi.yml
  format: yaml
  label: Article of Association -Company contracts services
  slug: article-of-association-company-contracts-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-article-of-association-company-contracts-services-openapi.yml
- filename: api360-unifonic-sms-openapi.yml
  format: yaml
  label: UNIFONIC - SMS
  slug: unifonic-sms
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-unifonic-sms-openapi.yml
- filename: api360-elm-otp-openapi.yml
  format: yaml
  label: Elm OTP
  slug: elm-otp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-otp-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: api360.sa
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  1 15:50:48 2027 GMT
  host: api360.sa
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 09:16:52 2027 GMT
  host: gate.api360.sa
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 01:31:44 2027 GMT
  host: gate-test.api360.sa
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: API360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API360, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: API360
provider_slug: api360
slug: api360-domain-security
source_filename: api360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api360.sa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:50:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gate.api360.sa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 09:16:52 2027 GMT\n  hsts: null\n- host: gate-test.api360.sa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:31:44 2027 GMT\n  hsts: null\ndomains:\n- domain: api360.sa\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api360/security/api360-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Saudi Arabia
- API Marketplace
- Government APIs
- Open Banking
- Integration
- Digital Identity
- Business Registry
- National Address
- Employment Verification
- SMS
- Saudi Government
---

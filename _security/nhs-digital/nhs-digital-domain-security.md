---
api_specs:
- filename: nhs-digital-booking-api-openapi.yml
  format: yaml
  label: NHS Digital Booking API
  slug: nhs-digital-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-booking-api-openapi.yml
- filename: nhs-digital-communication-api-openapi.yml
  format: yaml
  label: NHS Digital Communication API
  slug: nhs-digital-communication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-communication-api-openapi.yml
- filename: nhs-digital-message-api-openapi.yml
  format: yaml
  label: NHS Digital Message API
  slug: nhs-digital-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-message-api-openapi.yml
- filename: nhs-digital-metadata-api-openapi.yml
  format: yaml
  label: NHS Digital Metadata API
  slug: nhs-digital-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-metadata-api-openapi.yml
- filename: nhs-digital-r4-api-openapi.yml
  format: yaml
  label: NHS Digital R4 API
  slug: nhs-digital-r4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-r4-api-openapi.yml
- filename: nhs-digital-referral-api-openapi.yml
  format: yaml
  label: NHS Digital Referral API
  slug: nhs-digital-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-referral-api-openapi.yml
- filename: nhs-digital-slots-api-openapi.yml
  format: yaml
  label: NHS Digital Slots API
  slug: nhs-digital-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-slots-api-openapi.yml
- filename: nhs-digital-stu3-api-openapi.yml
  format: yaml
  label: NHS Digital STU3 API
  slug: nhs-digital-stu3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-stu3-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nhs.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: www.nhs.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 04:53:11 2027 GMT
  host: digital.nhs.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: api.service.nhs.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NHS Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NHS Digital, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NHS Digital
provider_slug: nhs-digital
slug: nhs-digital-domain-security
source_filename: nhs-digital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: digital.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 04:53:11 2027 GMT\n  hsts: null\n- host: api.service.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nhs.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nhs-digital/security/nhs-digital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- NHS
- Health
- FHIR
- United Kingdom
- Patient Demographics
- Prescriptions
- Referrals
- Clinical Data
- Digital Health
- Government
---

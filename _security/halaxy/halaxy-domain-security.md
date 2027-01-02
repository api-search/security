---
api_specs:
- filename: halaxy-appointment-api-openapi.yml
  format: yaml
  label: Halaxy Appointment API
  slug: halaxy-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-appointment-api-openapi.yml
- filename: halaxy-chargeitemdefinition-api-openapi.yml
  format: yaml
  label: Halaxy Charge Item Definition API
  slug: halaxy-chargeitemdefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-chargeitemdefinition-api-openapi.yml
- filename: halaxy-coverage-api-openapi.yml
  format: yaml
  label: Halaxy Coverage API
  slug: halaxy-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-coverage-api-openapi.yml
- filename: halaxy-invoice-api-openapi.yml
  format: yaml
  label: Halaxy Invoice API
  slug: halaxy-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-invoice-api-openapi.yml
- filename: halaxy-invoiceline-api-openapi.yml
  format: yaml
  label: Halaxy Invoice Line API
  slug: halaxy-invoiceline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-invoiceline-api-openapi.yml
- filename: halaxy-organization-api-openapi.yml
  format: yaml
  label: Halaxy Organization API
  slug: halaxy-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-organization-api-openapi.yml
- filename: halaxy-patient-api-openapi.yml
  format: yaml
  label: Halaxy Patient API
  slug: halaxy-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-patient-api-openapi.yml
- filename: halaxy-paymenttransaction-api-openapi.yml
  format: yaml
  label: Halaxy Payment Transaction API
  slug: halaxy-paymenttransaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-paymenttransaction-api-openapi.yml
- filename: halaxy-practitioner-api-openapi.yml
  format: yaml
  label: Halaxy Practitioner API
  slug: halaxy-practitioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-practitioner-api-openapi.yml
- filename: halaxy-referral-api-openapi.yml
  format: yaml
  label: Halaxy Referral API
  slug: halaxy-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-referral-api-openapi.yml
- filename: halaxy-referraldefinition-api-openapi.yml
  format: yaml
  label: Halaxy Referral Definition API
  slug: halaxy-referraldefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-referraldefinition-api-openapi.yml
- filename: halaxy-schedule-api-openapi.yml
  format: yaml
  label: Halaxy Schedule API
  slug: halaxy-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-schedule-api-openapi.yml
- filename: halaxy-slot-api-openapi.yml
  format: yaml
  label: Halaxy Slot API
  slug: halaxy-slot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-slot-api-openapi.yml
- filename: halaxy-capability-statement-api-openapi.yml
  format: yaml
  label: Halaxy Capability Statement API
  slug: halaxy-capability-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-capability-statement-api-openapi.yml
- filename: halaxy-document-reference-api-openapi.yml
  format: yaml
  label: Halaxy Document Reference API
  slug: halaxy-document-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-document-reference-api-openapi.yml
- filename: halaxy-healthcare-service-api-openapi.yml
  format: yaml
  label: Halaxy Healthcare Service API
  slug: halaxy-healthcare-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-healthcare-service-api-openapi.yml
- filename: halaxy-practitioner-role-api-openapi.yml
  format: yaml
  label: Halaxy Practitioner Role API
  slug: halaxy-practitioner-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-practitioner-role-api-openapi.yml
- filename: halaxy-search-parameter-api-openapi.yml
  format: yaml
  label: Halaxy Search Parameter API
  slug: halaxy-search-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halaxy/openapi/halaxy-search-parameter-api-openapi.yml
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
  domain: halaxy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: www.halaxy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 14:06:52 2027 GMT
  host: developers.halaxy.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: au-api.halaxy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Halaxy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Halaxy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Halaxy
provider_slug: halaxy
slug: halaxy-domain-security
source_filename: halaxy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.halaxy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.halaxy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:06:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: au-api.halaxy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: halaxy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/halaxy/security/halaxy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Practice Management
- FHIR
- Telehealth
- Appointments
- Billing
- Patients
---

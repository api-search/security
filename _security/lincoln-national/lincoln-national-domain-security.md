---
api_specs:
- filename: lincoln-national-enrollment-api-openapi.yml
  format: yaml
  label: Lincoln National Enrollment API
  slug: lincoln-national-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lincoln-national/openapi/lincoln-national-enrollment-api-openapi.yml
- filename: lincoln-national-eoi-api-openapi.yml
  format: yaml
  label: Lincoln National Eoi API
  slug: lincoln-national-eoi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lincoln-national/openapi/lincoln-national-eoi-api-openapi.yml
- filename: lincoln-national-plan-design-api-openapi.yml
  format: yaml
  label: Lincoln National Plan Design API
  slug: lincoln-national-plan-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lincoln-national/openapi/lincoln-national-plan-design-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lincolnfinancial.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mylincolnportal.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: www.lincolnfinancial.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.mylincolnportal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lincoln National Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lincoln National, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lincoln National
provider_slug: lincoln-national
slug: lincoln-national-domain-security
source_filename: lincoln-national-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lincolnfinancial.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.mylincolnportal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lincolnfinancial.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mylincolnportal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lincoln-national/security/lincoln-national-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Annuities
- Benefits
- Enrollment
- Human Resources
- Insurance
- Retirement
- Fortune 500
- Employee Benefits
---

---
api_specs:
- filename: adopets-payment-request-api-openapi.yml
  format: yaml
  label: Adopets Payment Request API
  slug: adopets-payment-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adopets/openapi/adopets-payment-request-api-openapi.yml
- filename: adopets-payment-transaction-api-openapi.yml
  format: yaml
  label: Adopets Payment Transaction API
  slug: adopets-payment-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adopets/openapi/adopets-payment-transaction-api-openapi.yml
- filename: adopets-system-auth-api-openapi.yml
  format: yaml
  label: Adopets System Auth API
  slug: adopets-system-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adopets/openapi/adopets-system-auth-api-openapi.yml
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
  domain: adopets.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adopets.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: adopets.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 13:37:31 2027 GMT
  host: developers.adopets.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: service.api.dev.adopets.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adopets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adopets, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Adopets
provider_slug: adopets
slug: adopets-domain-security
source_filename: adopets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adopets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: false\n- host: developers.adopets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:37:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: service.api.dev.adopets.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: adopets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: adopets.app\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adopets/security/adopets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pet Adoption
- Animal Welfare
- Shelters and Rescues
- Adoption Management
- Payments
- Nonprofit Technology
- Software-as-a-Service
- Company
---

---
api_specs:
- filename: chulalongkorn-curriculum-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Curriculum API
  slug: chulalongkorn-curriculum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-curriculum-api-openapi.yml
- filename: chulalongkorn-meta-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Meta API
  slug: chulalongkorn-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-meta-api-openapi.yml
- filename: chulalongkorn-about-api-openapi.yml
  format: yaml
  label: Chulalongkorn University About API
  slug: chulalongkorn-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-about-api-openapi.yml
- filename: chulalongkorn-admin-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Admin API
  slug: chulalongkorn-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-admin-api-openapi.yml
- filename: chulalongkorn-chulasso-service-api-openapi.yml
  format: yaml
  label: Chulalongkorn University ChulaSSO Service API
  slug: chulalongkorn-chulasso-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-chulasso-service-api-openapi.yml
- filename: chulalongkorn-html-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Html API
  slug: chulalongkorn-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-html-api-openapi.yml
- filename: chulalongkorn-login-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Login API
  slug: chulalongkorn-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-login-api-openapi.yml
- filename: chulalongkorn-logout-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Logout API
  slug: chulalongkorn-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-logout-api-openapi.yml
- filename: chulalongkorn-myapps-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Myapps API
  slug: chulalongkorn-myapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-myapps-api-openapi.yml
- filename: chulalongkorn-qr-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Qr API
  slug: chulalongkorn-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-qr-api-openapi.yml
- filename: chulalongkorn-qrvalidation-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Qr Validation API
  slug: chulalongkorn-qrvalidation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-qrvalidation-api-openapi.yml
- filename: chulalongkorn-servicevalidation-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Service Validation API
  slug: chulalongkorn-servicevalidation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-servicevalidation-api-openapi.yml
- filename: chulalongkorn-tickets-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Tickets API
  slug: chulalongkorn-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-tickets-api-openapi.yml
- filename: chulalongkorn-users-api-openapi.yml
  format: yaml
  label: Chulalongkorn University Users API
  slug: chulalongkorn-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-users-api-openapi.yml
- filename: chulalongkorn-2-fa-api-openapi.yml
  format: yaml
  label: Chulalongkorn University 2 FA API
  slug: chulalongkorn-2-fa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chulalongkorn/openapi/chulalongkorn-2-fa-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: chula.ac.th
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: www.chula.ac.th
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 11:03:57 2027 GMT
  host: digiverse.chula.ac.th
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 02:09:23 2027 GMT
  host: digital.car.chula.ac.th
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chulalongkorn University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chulalongkorn University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Chulalongkorn University
provider_slug: chulalongkorn
slug: chulalongkorn-domain-security
source_filename: chulalongkorn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chula.ac.th\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: digiverse.chula.ac.th\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:03:57 2027 GMT\n  hsts: false\n- host: digital.car.chula.ac.th\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 02:09:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: chula.ac.th\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/chulalongkorn/security/chulalongkorn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Research
- Thailand
- Bangkok
- Identity Federation
- SSO
- Course Catalog
- Research Repository
- Library
- Open Access
- OAI-PMH
---

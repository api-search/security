---
api_specs:
- filename: recruitee-c-api-openapi.yml
  format: yaml
  label: Recruitee C API
  slug: recruitee-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recruitee/openapi/recruitee-c-api-openapi.yml
- filename: recruitee-i-api-openapi.yml
  format: yaml
  label: Recruitee I API
  slug: recruitee-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recruitee/openapi/recruitee-i-api-openapi.yml
- filename: recruitee-offers-api-openapi.yml
  format: yaml
  label: Recruitee Offers API
  slug: recruitee-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recruitee/openapi/recruitee-offers-api-openapi.yml
- filename: recruitee-p-api-openapi.yml
  format: yaml
  label: Recruitee P API
  slug: recruitee-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recruitee/openapi/recruitee-p-api-openapi.yml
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
  domain: recruitee.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 28 17:44:49 2027 GMT
  host: recruitee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 14:11:51 2027 GMT
  host: docs.recruitee.com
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
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: api.recruitee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Recruitee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recruitee, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Recruitee
provider_slug: recruitee
slug: recruitee-domain-security
source_filename: recruitee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recruitee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:44:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.recruitee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:11:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.recruitee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: recruitee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recruitee/security/recruitee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Recruiting
- Applicant Tracking
- Human Resources
- Hiring
- Careers Site
- Tellent
---

---
api_specs:
- filename: iproov-enrol-api-openapi.yml
  format: yaml
  label: iProov Enrol API
  slug: iproov-enrol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iproov/openapi/iproov-enrol-api-openapi.yml
- filename: iproov-management-api-openapi.yml
  format: yaml
  label: iProov Management API
  slug: iproov-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iproov/openapi/iproov-management-api-openapi.yml
- filename: iproov-user-api-openapi.yml
  format: yaml
  label: iProov User API
  slug: iproov-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iproov/openapi/iproov-user-api-openapi.yml
- filename: iproov-verify-api-openapi.yml
  format: yaml
  label: iProov Verify API
  slug: iproov-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iproov/openapi/iproov-verify-api-openapi.yml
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
  domain: iproov.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - notion
hosts:
- cert_expires: Apr  4 12:19:25 2027 GMT
  host: www.iproov.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 21:11:47 2027 GMT
  host: docs.iproov.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:52:59 2027 GMT
  host: portal.iproov.com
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
name: iProov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iProov, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: iProov
provider_slug: iproov
slug: iproov-domain-security
source_filename: iproov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iproov.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 12:19:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.iproov.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:11:47 2027 GMT\n  hsts: false\n- host: portal.iproov.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:52:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iproov.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iproov/security/iproov-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biometrics
- Identity Verification
- Authentication
- Liveness Detection
- Face Verification
- Fraud Prevention
- Deepfake Detection
---

---
api_specs:
- filename: unum-authentication-api-openapi.yml
  format: yaml
  label: Unum Authentication API
  slug: unum-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unum/openapi/unum-authentication-api-openapi.yml
- filename: unum-billing-api-openapi.yml
  format: yaml
  label: Unum Billing API
  slug: unum-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unum/openapi/unum-billing-api-openapi.yml
- filename: unum-eligibility-api-openapi.yml
  format: yaml
  label: Unum Eligibility API
  slug: unum-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unum/openapi/unum-eligibility-api-openapi.yml
- filename: unum-enrollment-api-openapi.yml
  format: yaml
  label: Unum Enrollment API
  slug: unum-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unum/openapi/unum-enrollment-api-openapi.yml
- filename: unum-evidence-of-insurability-api-openapi.yml
  format: yaml
  label: Unum Evidence of Insurability API
  slug: unum-evidence-of-insurability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unum/openapi/unum-evidence-of-insurability-api-openapi.yml
- filename: unum-leave-management-api-openapi.yml
  format: yaml
  label: Unum Leave Management API
  slug: unum-leave-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unum/openapi/unum-leave-management-api-openapi.yml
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
  domain: unum.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.unum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.unum.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
- cert_expires: May  6 23:59:59 2027 GMT
  host: api.unum.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unum
provider_slug: unum
slug: unum-domain-security
source_filename: unum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.unum.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\n- host: api.unum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: unum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unum/security/unum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Benefits Administration
- HR Integration
- Disability Insurance
- Life Insurance
- Fortune 500
- Employee Benefits
---

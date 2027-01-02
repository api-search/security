---
api_specs:
- filename: aflac-claims-api-openapi.yml
  format: yaml
  label: aflac Claims API
  slug: aflac-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aflac/openapi/aflac-claims-api-openapi.yml
- filename: aflac-eligibility-api-openapi.yml
  format: yaml
  label: aflac Eligibility API
  slug: aflac-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aflac/openapi/aflac-eligibility-api-openapi.yml
- filename: aflac-enrollment-api-openapi.yml
  format: yaml
  label: aflac Enrollment API
  slug: aflac-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aflac/openapi/aflac-enrollment-api-openapi.yml
- filename: aflac-groups-api-openapi.yml
  format: yaml
  label: aflac Groups API
  slug: aflac-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aflac/openapi/aflac-groups-api-openapi.yml
- filename: aflac-policies-api-openapi.yml
  format: yaml
  label: aflac Policies API
  slug: aflac-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aflac/openapi/aflac-policies-api-openapi.yml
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
  domain: aflac.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: docs.enterprise-connect.aflac.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 15:39:08 2027 GMT
  host: www.aflac.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: enterprise-connect.aflac.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aflac Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aflac, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aflac
provider_slug: aflac
slug: aflac-domain-security
source_filename: aflac-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.enterprise-connect.aflac.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.aflac.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:39:08 2027 GMT\n  hsts: null\n- host: enterprise-connect.aflac.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aflac.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n   \
  \ published: false\n"
source_yaml_url: https://artifacts.apis.io/aflac/security/aflac-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Insurance
- Supplemental Insurance
- Employee Benefits
- Claims
- Enrollment
- Policy Administration
- Enterprise Integration
---

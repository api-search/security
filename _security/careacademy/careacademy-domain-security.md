---
api_specs:
- filename: careacademy-compliance-report-api-openapi.yml
  format: yaml
  label: CareAcademy Compliance Report API
  slug: careacademy-compliance-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/careacademy/openapi/careacademy-compliance-report-api-openapi.yml
- filename: careacademy-locations-api-openapi.yml
  format: yaml
  label: CareAcademy Locations API
  slug: careacademy-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/careacademy/openapi/careacademy-locations-api-openapi.yml
- filename: careacademy-organizations-api-openapi.yml
  format: yaml
  label: CareAcademy Organizations API
  slug: careacademy-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/careacademy/openapi/careacademy-organizations-api-openapi.yml
- filename: careacademy-practitioners-api-openapi.yml
  format: yaml
  label: CareAcademy Practitioners API
  slug: careacademy-practitioners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/careacademy/openapi/careacademy-practitioners-api-openapi.yml
- filename: careacademy-sign-in-url-api-openapi.yml
  format: yaml
  label: CareAcademy Sign In Url API
  slug: careacademy-sign-in-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/careacademy/openapi/careacademy-sign-in-url-api-openapi.yml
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
  domain: careacademy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swaggerhub.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 00:37:17 2027 GMT
  host: careacademy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: app.swaggerhub.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 00:37:17 2027 GMT
  host: go.careacademy.com
  hsts: true
  hsts_max_age: 604800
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
name: CareAcademy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CareAcademy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CareAcademy
provider_slug: careacademy
slug: careacademy-domain-security
source_filename: careacademy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: careacademy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:37:17 2027 GMT\n  hsts: null\n- host: app.swaggerhub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\n- host: go.careacademy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:37:17 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: careacademy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: swaggerhub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/careacademy/security/careacademy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Training
- Education
- Compliance
- Home Care
- Hospice
- Senior Living
- Healthcare
- Workforce Management
- SSO
- Caregivers
---

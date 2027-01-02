---
api_specs:
- filename: absence-io-absences-api-openapi.yml
  format: yaml
  label: Absence.io Absences API
  slug: absence-io-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-absences-api-openapi.yml
- filename: absence-io-allowances-api-openapi.yml
  format: yaml
  label: Absence.io Allowances API
  slug: absence-io-allowances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-allowances-api-openapi.yml
- filename: absence-io-departments-api-openapi.yml
  format: yaml
  label: Absence.io Departments API
  slug: absence-io-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-departments-api-openapi.yml
- filename: absence-io-locations-api-openapi.yml
  format: yaml
  label: Absence.io Locations API
  slug: absence-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-locations-api-openapi.yml
- filename: absence-io-reason-types-api-openapi.yml
  format: yaml
  label: Absence.io Reason Types API
  slug: absence-io-reason-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-reason-types-api-openapi.yml
- filename: absence-io-timespans-api-openapi.yml
  format: yaml
  label: Absence.io Timespans API
  slug: absence-io-timespans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-timespans-api-openapi.yml
- filename: absence-io-users-api-openapi.yml
  format: yaml
  label: Absence.io Users API
  slug: absence-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: absence.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 22 23:20:24 2027 GMT
  host: www.absence.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 09:54:22 2027 GMT
  host: app.absence.io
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
name: Absence.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Absence.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Absence.io
provider_slug: absence-io
slug: absence-io-domain-security
source_filename: absence-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.absence.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:20:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.absence.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:54:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: absence.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/absence-io/security/absence-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Absences
- Employees
- Leave Management
- Human Resources
---

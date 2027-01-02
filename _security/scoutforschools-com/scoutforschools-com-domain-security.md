---
api_specs:
- filename: scoutforschools-com-access-tokens-api-openapi.yml
  format: yaml
  label: Scout Access tokens API
  slug: scoutforschools-com-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-access-tokens-api-openapi.yml
- filename: scoutforschools-com-attendance-api-openapi.yml
  format: yaml
  label: Scout Attendance API
  slug: scoutforschools-com-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-attendance-api-openapi.yml
- filename: scoutforschools-com-enrollment-invitations-api-openapi.yml
  format: yaml
  label: Scout Enrollment invitations API
  slug: scoutforschools-com-enrollment-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-invitations-api-openapi.yml
- filename: scoutforschools-com-enrollment-submissions-api-openapi.yml
  format: yaml
  label: Scout Enrollment submissions API
  slug: scoutforschools-com-enrollment-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-submissions-api-openapi.yml
- filename: scoutforschools-com-master-agreements-api-openapi.yml
  format: yaml
  label: Scout Master agreements API
  slug: scoutforschools-com-master-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-master-agreements-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-1-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.1 API
  slug: scoutforschools-com-oneroster-1-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-1-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-2-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.2 API
  slug: scoutforschools-com-oneroster-1-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-2-api-openapi.yml
- filename: scoutforschools-com-staff-associations-api-openapi.yml
  format: yaml
  label: Scout Staff associations API
  slug: scoutforschools-com-staff-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-staff-associations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scoutforschools.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: May 28 16:00:28 2027 GMT
  host: scoutforschools.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scout
provider_slug: scoutforschools-com
slug: scoutforschools-com-domain-security
source_filename: scoutforschools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scoutforschools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 16:00:28 2027 GMT\n  hsts: false\ndomains:\n- domain: scoutforschools.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scoutforschools-com/security/scoutforschools-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Education
- K-12
- Student Information System
- OneRoster
- Rostering
- Enrollment
- Attendance
---

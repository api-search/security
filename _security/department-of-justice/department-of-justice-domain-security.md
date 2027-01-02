---
api_specs:
- filename: department-of-justice-agency-component-api-openapi.yml
  format: yaml
  label: Department of Justice Agency Component API
  slug: department-of-justice-agency-component-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-agency-component-api-openapi.yml
- filename: department-of-justice-agency-taxonomy-api-openapi.yml
  format: yaml
  label: Department of Justice Agency Taxonomy API
  slug: department-of-justice-agency-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-agency-taxonomy-api-openapi.yml
- filename: department-of-justice-annual-foia-report-data-api-openapi.yml
  format: yaml
  label: Department of Justice Annual FOIA Report Data API
  slug: department-of-justice-annual-foia-report-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-annual-foia-report-data-api-openapi.yml
- filename: department-of-justice-cfo-committee-api-openapi.yml
  format: yaml
  label: Department of Justice CFO Committee API
  slug: department-of-justice-cfo-committee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-cfo-committee-api-openapi.yml
- filename: department-of-justice-cfo-council-api-openapi.yml
  format: yaml
  label: Department of Justice CFO Council API
  slug: department-of-justice-cfo-council-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-cfo-council-api-openapi.yml
- filename: department-of-justice-cfo-meeting-api-openapi.yml
  format: yaml
  label: Department of Justice CFO Meeting API
  slug: department-of-justice-cfo-meeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-cfo-meeting-api-openapi.yml
- filename: department-of-justice-cfo-page-api-openapi.yml
  format: yaml
  label: Department of Justice CFO Page API
  slug: department-of-justice-cfo-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-cfo-page-api-openapi.yml
- filename: department-of-justice-quarterly-foia-report-data-api-openapi.yml
  format: yaml
  label: Department of Justice Quarterly FOIA Report Data API
  slug: department-of-justice-quarterly-foia-report-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-justice/openapi/department-of-justice-quarterly-foia-report-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: justice.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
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
  domain: ojp.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: www.justice.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: bjs.ojp.gov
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
- cert_expires: Feb 23 21:50:36 2027 GMT
  host: api.ojp.gov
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
name: Department of Justice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Department of Justice, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Department of Justice
provider_slug: department-of-justice
slug: department-of-justice-domain-security
source_filename: department-of-justice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.justice.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bjs.ojp.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ojp.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:50:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: justice.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ojp.gov\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/department-of-justice/security/department-of-justice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Bureau of Justice Statistics
- Crime
- Federal Government
- FOIA
- Justice
- News
- Open Data
- Press Releases
- Statistics
---

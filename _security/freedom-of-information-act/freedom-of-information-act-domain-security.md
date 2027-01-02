---
api_specs:
- filename: freedom-of-information-act-agency-components-api-openapi.yml
  format: yaml
  label: Freedom of Information Act Agency Components API
  slug: freedom-of-information-act-agency-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedom-of-information-act/openapi/freedom-of-information-act-agency-components-api-openapi.yml
- filename: freedom-of-information-act-agency-submission-api-openapi.yml
  format: yaml
  label: Freedom of Information Act Agency Submission API
  slug: freedom-of-information-act-agency-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedom-of-information-act/openapi/freedom-of-information-act-agency-submission-api-openapi.yml
- filename: freedom-of-information-act-annual-reports-api-openapi.yml
  format: yaml
  label: Freedom of Information Act Annual Reports API
  slug: freedom-of-information-act-annual-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedom-of-information-act/openapi/freedom-of-information-act-annual-reports-api-openapi.yml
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
  domain: foia.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: www.foia.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 13:21:28 2027 GMT
  host: api.foia.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Freedom of Information Act Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freedom of Information Act, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Freedom of Information Act
provider_slug: freedom-of-information-act
slug: freedom-of-information-act-domain-security
source_filename: freedom-of-information-act-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.foia.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.foia.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 13:21:28 2027 GMT\n  hsts: null\ndomains:\n- domain: foia.gov\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freedom-of-information-act/security/freedom-of-information-act-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Federal Government
- FOIA
- Transparency
---

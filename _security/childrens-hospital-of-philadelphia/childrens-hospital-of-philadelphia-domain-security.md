---
api_specs:
- filename: childrens-hospital-of-philadelphia-bulk-data-api-openapi.yml
  format: yaml
  label: Children's Hospital of Philadelphia Bulk Data API
  slug: childrens-hospital-of-philadelphia-bulk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/childrens-hospital-of-philadelphia/openapi/childrens-hospital-of-philadelphia-bulk-data-api-openapi.yml
- filename: childrens-hospital-of-philadelphia-patient-access-api-openapi.yml
  format: yaml
  label: Children's Hospital of Philadelphia Patient Access API
  slug: childrens-hospital-of-philadelphia-patient-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/childrens-hospital-of-philadelphia/openapi/childrens-hospital-of-philadelphia-patient-access-api-openapi.yml
- filename: childrens-hospital-of-philadelphia-provider-directory-api-openapi.yml
  format: yaml
  label: Children's Hospital of Philadelphia Provider Directory API
  slug: childrens-hospital-of-philadelphia-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/childrens-hospital-of-philadelphia/openapi/childrens-hospital-of-philadelphia-provider-directory-api-openapi.yml
- filename: childrens-hospital-of-philadelphia-smart-api-openapi.yml
  format: yaml
  label: Children's Hospital of Philadelphia SMART API
  slug: childrens-hospital-of-philadelphia-smart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/childrens-hospital-of-philadelphia/openapi/childrens-hospital-of-philadelphia-smart-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chop.edu
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - microsoft
  - openai
hosts:
- cert_expires: Mar 12 17:09:24 2027 GMT
  host: www.chop.edu
  hsts: true
  hsts_max_age: 1000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: mychop.chop.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jul  1 23:59:59 2027 GMT
  host: link2chop.chop.edu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Children's Hospital of Philadelphia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Children''s Hospital of Philadelphia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Children's Hospital of Philadelphia
provider_slug: childrens-hospital-of-philadelphia
slug: childrens-hospital-of-philadelphia-domain-security
source_filename: childrens-hospital-of-philadelphia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chop.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 17:09:24 2027 GMT\n  hsts: true\n  hsts_max_age: 1000\n- host: mychop.chop.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: link2chop.chop.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chop.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/childrens-hospital-of-philadelphia/security/childrens-hospital-of-philadelphia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Pediatrics
- FHIR
- SMART on FHIR
- Patient Access
- Provider Directory
- CMS Interoperability
- US Core
- Bulk Data
- Research Data
- Open Data
---

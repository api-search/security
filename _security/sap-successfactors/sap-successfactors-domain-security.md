---
api_specs:
- filename: sap-successfactors-empemployment-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors EmpEmployment API
  slug: sap-successfactors-empemployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-empemployment-api-openapi.yml
- filename: sap-successfactors-empjob-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors EmpJob API
  slug: sap-successfactors-empjob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-empjob-api-openapi.yml
- filename: sap-successfactors-focompany-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors FOCompany API
  slug: sap-successfactors-focompany-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-focompany-api-openapi.yml
- filename: sap-successfactors-perperson-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors PerPerson API
  slug: sap-successfactors-perperson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-perperson-api-openapi.yml
- filename: sap-successfactors-upsert-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors Upsert API
  slug: sap-successfactors-upsert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-upsert-api-openapi.yml
- filename: sap-successfactors-user-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors User API
  slug: sap-successfactors-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-user-api-openapi.yml
- filename: sap-successfactors-user-userid-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors User('{userId}') API
  slug: sap-successfactors-user-userid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-user-userid-api-openapi.yml
- filename: sap-successfactors-oauth-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors OAUTH API
  slug: sap-successfactors-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-oauth-api-openapi.yml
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
  domain: sap.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: successfactors.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun  1 23:59:59 2027 GMT
  host: www.sap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: help.sap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: api.successfactors.com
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
name: SAP SuccessFactors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAP SuccessFactors, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SAP SuccessFactors
provider_slug: sap-successfactors
slug: sap-successfactors-domain-security
source_filename: sap-successfactors-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 23:59:59 2027 GMT\n  hsts: null\n- host: help.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.successfactors.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: successfactors.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sap-successfactors/security/sap-successfactors-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- HCM
- Human Resources
- Talent Management
- Payroll
- Enterprise
- SAP
---

---
api_specs:
- filename: clover-health-fhir-r4-formulary-api-api-openapi.yml
  format: yaml
  label: Clover Health Fhir R4 Formulary API
  slug: clover-health-fhir-r4-formulary-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clover-health/openapi/clover-health-fhir-r4-formulary-api-api-openapi.yml
- filename: clover-health-fhir-r4-providerdirectory-api-api-openapi.yml
  format: yaml
  label: Clover Health FHIR R4 ProviderDirectory API
  slug: clover-health-fhir-r4-providerdirectory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clover-health/openapi/clover-health-fhir-r4-providerdirectory-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloverhealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb 13 15:53:04 2027 GMT
  host: www.cloverhealth.com
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 18:52:58 2027 GMT
  host: public-api.cloverhealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Clover Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clover Health, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clover Health
provider_slug: clover-health
slug: clover-health-domain-security
source_filename: clover-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloverhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:53:04 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\n- host: public-api.cloverhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:52:58 2027 GMT\n  hsts: null\ndomains:\n- domain: cloverhealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clover-health/security/clover-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Health Insurance
- Medicare Advantage
- FHIR
- Interoperability
- Provider Directory
- Formulary
- Patient Access
- Payers
---

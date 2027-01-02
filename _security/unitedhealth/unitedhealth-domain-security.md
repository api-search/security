---
api_specs:
- filename: unitedhealth-clinical-data-api-openapi.yml
  format: yaml
  label: UnitedHealth Group Clinical Data API
  slug: unitedhealth-clinical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealth/openapi/unitedhealth-clinical-data-api-openapi.yml
- filename: unitedhealth-drug-formulary-api-openapi.yml
  format: yaml
  label: UnitedHealth Group Drug Formulary API
  slug: unitedhealth-drug-formulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealth/openapi/unitedhealth-drug-formulary-api-openapi.yml
- filename: unitedhealth-patient-access-api-openapi.yml
  format: yaml
  label: UnitedHealth Group Patient Access API
  slug: unitedhealth-patient-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealth/openapi/unitedhealth-patient-access-api-openapi.yml
- filename: unitedhealth-provider-directory-api-openapi.yml
  format: yaml
  label: UnitedHealth Group Provider Directory API
  slug: unitedhealth-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealth/openapi/unitedhealth-provider-directory-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuemail "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uhc.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: www.uhc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.uhc.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UnitedHealth Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UnitedHealth Group, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: UnitedHealth Group
provider_slug: unitedhealth
slug: unitedhealth-domain-security
source_filename: unitedhealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uhc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\n- host: api.uhc.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: uhc.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuemail \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unitedhealth/security/unitedhealth-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Healthcare
- Health Insurance
- FHIR
- Claims
- Interoperability
- Fortune 100
---

---
api_specs:
- filename: unitedhealthcare-claims-api-openapi.yml
  format: yaml
  label: UnitedHealthcare Claims API
  slug: unitedhealthcare-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealthcare/openapi/unitedhealthcare-claims-api-openapi.yml
- filename: unitedhealthcare-eligibility-api-openapi.yml
  format: yaml
  label: UnitedHealthcare Eligibility API
  slug: unitedhealthcare-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealthcare/openapi/unitedhealthcare-eligibility-api-openapi.yml
- filename: unitedhealthcare-formulary-api-openapi.yml
  format: yaml
  label: UnitedHealthcare Formulary API
  slug: unitedhealthcare-formulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealthcare/openapi/unitedhealthcare-formulary-api-openapi.yml
- filename: unitedhealthcare-patient-access-api-openapi.yml
  format: yaml
  label: UnitedHealthcare Patient Access API
  slug: unitedhealthcare-patient-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealthcare/openapi/unitedhealthcare-patient-access-api-openapi.yml
- filename: unitedhealthcare-prior-authorization-api-openapi.yml
  format: yaml
  label: UnitedHealthcare Prior Authorization API
  slug: unitedhealthcare-prior-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealthcare/openapi/unitedhealthcare-prior-authorization-api-openapi.yml
- filename: unitedhealthcare-provider-directory-api-openapi.yml
  format: yaml
  label: UnitedHealthcare Provider Directory API
  slug: unitedhealthcare-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealthcare/openapi/unitedhealthcare-provider-directory-api-openapi.yml
- filename: unitedhealthcare-providers-api-openapi.yml
  format: yaml
  label: UnitedHealthcare Providers API
  slug: unitedhealthcare-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitedhealthcare/openapi/unitedhealthcare-providers-api-openapi.yml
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
  domain: uhcprovider.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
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
- cert_expires: May 14 23:59:59 2027 GMT
  host: apimarketplace.uhcprovider.com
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
- host: api.uhcprovider.com
  https: false
  https_record:
    present: false
- host: api.uhc.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UnitedHealthcare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UnitedHealthcare, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: UnitedHealthcare
provider_slug: unitedhealthcare
slug: unitedhealthcare-domain-security
source_filename: unitedhealthcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apimarketplace.uhcprovider.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.uhcprovider.com\n  https_record:\n    present: false\n  https: false\n- host: api.uhc.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: uhcprovider.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: uhc.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuemail \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unitedhealthcare/security/unitedhealthcare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Health Insurance
- Healthcare
- FHIR
- Claims
- Eligibility
---

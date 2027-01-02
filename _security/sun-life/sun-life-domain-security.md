---
api_specs:
- filename: sun-life-authorize-api-openapi.yml
  format: yaml
  label: Sun Life Authorize API
  slug: sun-life-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-authorize-api-openapi.yml
- filename: sun-life-callback-api-openapi.yml
  format: yaml
  label: Sun Life Callback API
  slug: sun-life-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-callback-api-openapi.yml
- filename: sun-life-coverage-api-openapi.yml
  format: yaml
  label: Sun Life Coverage API
  slug: sun-life-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-coverage-api-openapi.yml
- filename: sun-life-endpoint-api-openapi.yml
  format: yaml
  label: Sun Life Endpoint API
  slug: sun-life-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-endpoint-api-openapi.yml
- filename: sun-life-location-api-openapi.yml
  format: yaml
  label: Sun Life Location API
  slug: sun-life-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-location-api-openapi.yml
- filename: sun-life-metadata-api-openapi.yml
  format: yaml
  label: Sun Life Metadata API
  slug: sun-life-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-metadata-api-openapi.yml
- filename: sun-life-organization-api-openapi.yml
  format: yaml
  label: Sun Life Organization API
  slug: sun-life-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-organization-api-openapi.yml
- filename: sun-life-patient-api-openapi.yml
  format: yaml
  label: Sun Life Patient API
  slug: sun-life-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-patient-api-openapi.yml
- filename: sun-life-practitioner-api-openapi.yml
  format: yaml
  label: Sun Life Practitioner API
  slug: sun-life-practitioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-practitioner-api-openapi.yml
- filename: sun-life-relatedperson-api-openapi.yml
  format: yaml
  label: Sun Life Related Person API
  slug: sun-life-relatedperson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-relatedperson-api-openapi.yml
- filename: sun-life-token-api-openapi.yml
  format: yaml
  label: Sun Life Token API
  slug: sun-life-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-token-api-openapi.yml
- filename: sun-life-tokenhook-api-openapi.yml
  format: yaml
  label: Sun Life Tokenhook API
  slug: sun-life-tokenhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-tokenhook-api-openapi.yml
- filename: sun-life-well-known-api-openapi.yml
  format: yaml
  label: Sun Life .well Known API
  slug: sun-life-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-well-known-api-openapi.yml
- filename: sun-life-healthcare-service-api-openapi.yml
  format: yaml
  label: Sun Life Healthcare Service API
  slug: sun-life-healthcare-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-healthcare-service-api-openapi.yml
- filename: sun-life-insurance-plan-api-openapi.yml
  format: yaml
  label: Sun Life Insurance Plan API
  slug: sun-life-insurance-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-insurance-plan-api-openapi.yml
- filename: sun-life-practitioner-role-api-openapi.yml
  format: yaml
  label: Sun Life Practitioner Role API
  slug: sun-life-practitioner-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sun-life/openapi/sun-life-practitioner-role-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sunlife.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dentaquest.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: www.sunlife.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: developers.dentaquest.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.dentaquest.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sun Life Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sun Life, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sun Life
provider_slug: sun-life
slug: sun-life-domain-security
source_filename: sun-life-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sunlife.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.dentaquest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.dentaquest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sunlife.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dentaquest.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sun-life/security/sun-life-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Canada
- Life Insurance
- Health Insurance
- Employee Benefits
- Group Benefits
- Dental Insurance
- Disability
- Wealth Management
- Financial Services
- Carrier
- FHIR
- Patient Access
- Provider Directory
- Interoperability
- CMS-9115-F
- Denta Quest
- SMART on FHIR
- Dental Benefits
---

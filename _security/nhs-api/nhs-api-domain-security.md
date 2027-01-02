---
api_specs:
- filename: nhs-api-codesystem-api-openapi.yml
  format: yaml
  label: NHS API CodeSystem API
  slug: nhs-api-codesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-codesystem-api-openapi.yml
- filename: nhs-api-list-id-api-openapi.yml
  format: yaml
  label: NHS API List{id} API
  slug: nhs-api-list-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-list-id-api-openapi.yml
- filename: nhs-api-metadata-api-openapi.yml
  format: yaml
  label: NHS API Metadata API
  slug: nhs-api-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-metadata-api-openapi.yml
- filename: nhs-api-organization-api-openapi.yml
  format: yaml
  label: NHS API Organization API
  slug: nhs-api-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-organization-api-openapi.yml
- filename: nhs-api-organizationaffiliation-api-openapi.yml
  format: yaml
  label: NHS API OrganizationAffiliation API
  slug: nhs-api-organizationaffiliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-organizationaffiliation-api-openapi.yml
- filename: nhs-api-r4-api-openapi.yml
  format: yaml
  label: NHS API R4 API
  slug: nhs-api-r4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-r4-api-openapi.yml
- filename: nhs-api-stu3-api-openapi.yml
  format: yaml
  label: NHS API STU3 API
  slug: nhs-api-stu3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-stu3-api-openapi.yml
- filename: nhs-api-valueset-api-openapi.yml
  format: yaml
  label: NHS API ValueSet API
  slug: nhs-api-valueset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-api/openapi/nhs-api-valueset-api-openapi.yml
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
  domain: nhs.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: www.nhs.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 04:53:11 2027 GMT
  host: digital.nhs.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: api.service.nhs.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NHS API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NHS API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NHS API
provider_slug: nhs-api
slug: nhs-api-domain-security
source_filename: nhs-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: digital.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 04:53:11 2027 GMT\n  hsts: null\n- host: api.service.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nhs.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nhs-api/security/nhs-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- FHIR
- NHS
- United Kingdom
- HL7
- Electronic Prescriptions
- Patient Demographics
- GP Connect
- NHS Login
- Interoperability
---

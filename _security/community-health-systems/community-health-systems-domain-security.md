---
api_specs:
- filename: community-health-systems-claims-api-openapi.yml
  format: yaml
  label: Community Health Systems Claims API
  slug: community-health-systems-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/community-health-systems/openapi/community-health-systems-claims-api-openapi.yml
- filename: community-health-systems-formulary-api-openapi.yml
  format: yaml
  label: Community Health Systems Formulary API
  slug: community-health-systems-formulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/community-health-systems/openapi/community-health-systems-formulary-api-openapi.yml
- filename: community-health-systems-patient-api-openapi.yml
  format: yaml
  label: Community Health Systems Patient API
  slug: community-health-systems-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/community-health-systems/openapi/community-health-systems-patient-api-openapi.yml
- filename: community-health-systems-practitioner-api-openapi.yml
  format: yaml
  label: Community Health Systems Practitioner API
  slug: community-health-systems-practitioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/community-health-systems/openapi/community-health-systems-practitioner-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chs.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - github
  - microsoft
  - twilio
hosts:
- cert_expires: Jan 24 18:46:33 2027 GMT
  host: www.chs.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.chs.net
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Community Health Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Community Health Systems, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Community Health Systems
provider_slug: community-health-systems
slug: community-health-systems-domain-security
source_filename: community-health-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chs.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:46:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.chs.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: chs.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - github\n  - microsoft\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/community-health-systems/security/community-health-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CMS-9115-F
- FHIR
- Healthcare
- Hospitals
- Interoperability
- Patient Access
- Provider Directory
- SMART on FHIR
- Fortune 500
---

---
api_specs:
- filename: smarthealthit-bulk-data-api-openapi.yml
  format: yaml
  label: SMART Health IT Bulk Data API
  slug: smarthealthit-bulk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthealthit/openapi/smarthealthit-bulk-data-api-openapi.yml
- filename: smarthealthit-clinical-records-api-openapi.yml
  format: yaml
  label: SMART Health IT Clinical Records API
  slug: smarthealthit-clinical-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthealthit/openapi/smarthealthit-clinical-records-api-openapi.yml
- filename: smarthealthit-conformance-api-openapi.yml
  format: yaml
  label: SMART Health IT Conformance API
  slug: smarthealthit-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthealthit/openapi/smarthealthit-conformance-api-openapi.yml
- filename: smarthealthit-patients-api-openapi.yml
  format: yaml
  label: SMART Health IT Patients API
  slug: smarthealthit-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthealthit/openapi/smarthealthit-patients-api-openapi.yml
- filename: smarthealthit-smart-app-launch-api-openapi.yml
  format: yaml
  label: SMART Health IT SMART App Launch API
  slug: smarthealthit-smart-app-launch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthealthit/openapi/smarthealthit-smart-app-launch-api-openapi.yml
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
  domain: smarthealthit.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smarthealth.cards
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 15:32:51 2027 GMT
  host: smarthealthit.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 11:01:51 2027 GMT
  host: smarthealth.cards
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 05:49:19 2027 GMT
  host: spec.smarthealth.cards
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SMART Health IT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMART Health IT, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SMART Health IT
provider_slug: smarthealthit
slug: smarthealthit-domain-security
source_filename: smarthealthit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smarthealthit.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:32:51 2027 GMT\n  hsts: false\n- host: smarthealth.cards\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:01:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: spec.smarthealth.cards\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:49:19 2027 GMT\n  hsts: false\ndomains:\n- domain: smarthealthit.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: smarthealth.cards\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarthealthit/security/smarthealthit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SMART on FHIR
- FHIR
- Health IT
- EHR Integration
- Clinical Data
- Clinical Records
- Patient Facing
- Open Standard
- Interoperability
---

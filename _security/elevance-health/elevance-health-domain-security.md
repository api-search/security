---
api_specs:
- filename: elevance-health-claims-api-openapi.yml
  format: yaml
  label: Elevance Health Claims API
  slug: elevance-health-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-claims-api-openapi.yml
- filename: elevance-health-conformance-api-openapi.yml
  format: yaml
  label: Elevance Health Conformance API
  slug: elevance-health-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-conformance-api-openapi.yml
- filename: elevance-health-coverage-api-openapi.yml
  format: yaml
  label: Elevance Health Coverage API
  slug: elevance-health-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-coverage-api-openapi.yml
- filename: elevance-health-patient-api-openapi.yml
  format: yaml
  label: Elevance Health Patient API
  slug: elevance-health-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-patient-api-openapi.yml
- filename: elevance-health-provider-directory-api-openapi.yml
  format: yaml
  label: Elevance Health Provider Directory API
  slug: elevance-health-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-provider-directory-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "symantec.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: anthem.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - slack
  - webex
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elevancehealth.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - slack
  - twilio
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.anthem.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: www.elevancehealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: totalview.healthos.elevancehealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Elevance Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elevance Health, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Elevance Health
provider_slug: elevance-health
slug: elevance-health-domain-security
source_filename: elevance-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anthem.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.elevancehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: totalview.healthos.elevancehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: anthem.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"symantec.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n\
  \  - slack\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: elevancehealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - slack\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elevance-health/security/elevance-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Healthcare
- Health Insurance
- FHIR
- Interoperability
- CMS Interoperability
- SMART on FHIR
- Da Vinci PDEX
- CARIN Blue Button
- Payers
- Provider Directory
- Formulary
- HL7
---

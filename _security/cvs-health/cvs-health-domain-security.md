---
api_specs:
- filename: cvs-health-openapi-generated.yml
  format: yaml
  label: CVS Health API
  slug: cvs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cvs-health/openapi/_ae-authored/cvs-health-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cvshealth.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - postman
  - webex
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.cvshealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: developer.cvshealth.com
  hsts: true
  hsts_max_age: 31104000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: sit1-api-mtls.cvshealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''sit1-api-mt'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CVS Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CVS Health, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CVS Health
provider_slug: cvs-health
slug: cvs-health-domain-security
source_filename: cvs-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cvshealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.cvshealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31104000\n- host: sit1-api-mtls.cvshealth.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''sit1-api-mt'\n  hsts: null\ndomains:\n- domain: cvshealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n \
  \ spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cvs-health/security/cvs-health-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Aetna
- Caremark
- CVS Pharmacy
- Digital Health
- FHIR
- Health Insurance
- Healthcare
- HIPAA
- Interoperability
- Medicare
- Minute Clinic
- Oak Street Health
- Pharmacy
- Pharmacy Benefits Management
- Prescriptions
- Retail Pharmacy
- Signify Health
- Fortune 100
---

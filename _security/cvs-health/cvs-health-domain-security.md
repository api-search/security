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
- caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "amazonaws.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: cvshealth.com
  spf: true
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.cvshealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CVS Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CVS Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CVS Health
provider_slug: cvs-health
slug: cvs-health-domain-security
source_filename: cvs-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cvshealth.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cvshealth.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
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

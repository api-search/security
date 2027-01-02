---
api_specs:
- filename: microbilt-openapi-generated.yml
  format: yaml
  label: Microbilt API
  slug: microbilt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microbilt/openapi/_ae-authored/microbilt-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "DigiCert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microbilt.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 27 23:59:59 2027 GMT
  host: microbilt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 03:23:02 2027 GMT
  host: developer.microbilt.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 23:59:59 2027 GMT
  host: apitest.microbilt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microbilt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microbilt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microbilt
provider_slug: microbilt
slug: microbilt-domain-security
source_filename: microbilt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: microbilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.microbilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:23:02 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: apitest.microbilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: microbilt.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"DigiCert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/microbilt/security/microbilt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Credit Decisioning
- Identity Verification
- Background Screening
- Business Credentialing
- Risk Management
- Alternative Credit Data
- Compliance
---

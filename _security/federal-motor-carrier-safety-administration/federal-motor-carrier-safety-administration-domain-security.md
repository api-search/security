---
api_specs:
- filename: federal-motor-carrier-safety-administration-carriers-api-openapi.yml
  format: yaml
  label: Federal Motor Carrier Safety Administration Carriers API
  slug: federal-motor-carrier-safety-administration-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-motor-carrier-safety-administration/openapi/federal-motor-carrier-safety-administration-carriers-api-openapi.yml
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
  domain: dot.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
hosts:
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: www.fmcsa.dot.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: mobile.fmcsa.dot.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Federal Motor Carrier Safety Administration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Federal Motor Carrier Safety Administration, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Federal Motor Carrier Safety Administration
provider_slug: federal-motor-carrier-safety-administration
slug: federal-motor-carrier-safety-administration-domain-security
source_filename: federal-motor-carrier-safety-administration-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fmcsa.dot.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: null\n- host: mobile.fmcsa.dot.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dot.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/federal-motor-carrier-safety-administration/security/federal-motor-carrier-safety-administration-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Safety
- Transportation
---

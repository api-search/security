---
api_specs:
- filename: usmortgagecalc-com-calculations-api-openapi.yml
  format: yaml
  label: Mortgage Calculator USA Calculations API
  slug: usmortgagecalc-com-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usmortgagecalc-com/openapi/usmortgagecalc-com-calculations-api-openapi.yml
- filename: usmortgagecalc-com-meta-api-openapi.yml
  format: yaml
  label: Mortgage Calculator USA Meta API
  slug: usmortgagecalc-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usmortgagecalc-com/openapi/usmortgagecalc-com-meta-api-openapi.yml
- filename: usmortgagecalc-com-reference-api-openapi.yml
  format: yaml
  label: Mortgage Calculator USA Reference API
  slug: usmortgagecalc-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usmortgagecalc-com/openapi/usmortgagecalc-com-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "pki.goog"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usmortgagecalc.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 22:05:51 2027 GMT
  host: usmortgagecalc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 15:48:21 2027 GMT
  host: www.usmortgagecalc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mortgage Calculator USA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mortgage Calculator USA, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Mortgage Calculator USA
provider_slug: usmortgagecalc-com
slug: usmortgagecalc-com-domain-security
source_filename: usmortgagecalc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usmortgagecalc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:05:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.usmortgagecalc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 15:48:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usmortgagecalc.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usmortgagecalc-com/security/usmortgagecalc-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Mortgage
- Calculator
- Finance
---

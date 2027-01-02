---
api_specs:
- filename: easyemailverification-com-account-api-openapi.yml
  format: yaml
  label: Easy Email Verification Account API
  slug: easyemailverification-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyemailverification-com/openapi/easyemailverification-com-account-api-openapi.yml
- filename: easyemailverification-com-bulk-verification-api-openapi.yml
  format: yaml
  label: Easy Email Verification Bulk Verification API
  slug: easyemailverification-com-bulk-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyemailverification-com/openapi/easyemailverification-com-bulk-verification-api-openapi.yml
- filename: easyemailverification-com-single-verification-api-openapi.yml
  format: yaml
  label: Easy Email Verification Single Verification API
  slug: easyemailverification-com-single-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyemailverification-com/openapi/easyemailverification-com-single-verification-api-openapi.yml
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
  domain: easyemailverification.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 21:47:59 2027 GMT
  host: www.easyemailverification.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.easyemailverification.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Easy Email Verification Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Easy Email Verification, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Easy Email Verification
provider_slug: easyemailverification-com
slug: easyemailverification-com-domain-security
source_filename: easyemailverification-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.easyemailverification.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:47:59 2027 GMT\n  hsts: false\n- host: api.easyemailverification.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: easyemailverification.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easyemailverification-com/security/easyemailverification-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email Verification
- Software-as-a-Service
- Data Validation
- Marketing
---

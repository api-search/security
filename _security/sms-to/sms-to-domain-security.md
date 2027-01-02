---
api_specs:
- filename: sms-to-openapi-generated.yml
  format: yaml
  label: SMS.to API
  slug: sms-to-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sms-to/openapi/_ae-authored/sms-to-openapi-generated.yml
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
  domain: sms.to
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - postman
hosts:
- cert_expires: Mar 14 11:31:48 2027 GMT
  host: sms.to
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 14:37:40 2027 GMT
  host: docs.sms.to
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 16:15:02 2027 GMT
  host: api.sms.to
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SMS.to Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMS.to, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SMS.to
provider_slug: sms-to
slug: sms-to-domain-security
source_filename: sms-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sms.to\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:31:48 2027 GMT\n  hsts: false\n- host: docs.sms.to\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 14:37:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sms.to\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:15:02 2027 GMT\n  hsts: false\ndomains:\n- domain: sms.to\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sms-to/security/sms-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SMS
- Messaging API
- Omnichannel Messaging
- Bulk SMS
- Verification
- HLR
- Viber Messaging
---

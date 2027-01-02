---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zelis.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - dropbox
  - globalsign
  - google
  - notion
  - twilio
hosts:
- cert_expires: Feb  9 12:19:41 2027 GMT
  host: www.zelis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: developer.zelis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: api.zelis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zelis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zelis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zelis
provider_slug: zelis
slug: zelis-domain-security
source_filename: zelis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zelis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:19:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.zelis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.zelis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zelis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - dropbox\n  - globalsign\n  - google\n  - notion\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zelis/security/zelis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Healthcare Payments
- Claims
- Payments
- Price Transparency
- Provider Directory
- Member Engagement
- Insurance
- Fintech
---

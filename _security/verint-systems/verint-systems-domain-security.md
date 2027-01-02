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
  domain: verint.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Mar 16 10:54:45 2027 GMT
  host: www.verint.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.verint.com
  https: false
  https_record:
    present: false
- cert_expires: May 28 23:59:59 2027 GMT
  host: api.verint.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Verint Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verint Systems, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Verint Systems
provider_slug: verint-systems
slug: verint-systems-domain-security
source_filename: verint-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.verint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 10:54:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: developer.verint.com\n  https_record:\n    present: false\n  https: false\n- host: api.verint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: verint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verint-systems/security/verint-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Security
- Customer Engagement
---

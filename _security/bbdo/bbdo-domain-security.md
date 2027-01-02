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
  domain: bbdo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - dropbox
  - google
  - miro
  - openai
hosts:
- cert_expires: Mar  6 11:15:04 2027 GMT
  host: bbdo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BBDO Worldwide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BBDO Worldwide, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BBDO Worldwide
provider_slug: bbdo
slug: bbdo-domain-security
source_filename: bbdo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bbdo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:15:04 2027 GMT\n  hsts: false\ndomains:\n- domain: bbdo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - dropbox\n  - google\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bbdo/security/bbdo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Marketing
- Creative
- Agency
- Agency Network
- Holding Company Subsidiary
- Brand Strategy
- Media
- Content
- WordPress
---

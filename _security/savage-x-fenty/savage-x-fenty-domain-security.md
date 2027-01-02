---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: savagex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 28 07:02:17 2027 GMT
  host: www.savagex.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Savage X Fenty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Savage X Fenty, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Savage X Fenty
provider_slug: savage-x-fenty
slug: savage-x-fenty-domain-security
source_filename: savage-x-fenty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.savagex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:02:17 2027 GMT\n  hsts: null\ndomains:\n- domain: savagex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/savage-x-fenty/security/savage-x-fenty-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fashion
- Apparel
- Lingerie
- Retail
- E-Commerce
- Direct to Consumer
- Subscription
---

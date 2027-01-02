---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "microsoft.com"
  - 0 issue "sectigo.com"
  - 0 issue "ssladmin.microsoft.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quad.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - microsoft
  - openai
  - twilio
  - webex
hosts:
- cert_expires: Mar  1 10:02:25 2027 GMT
  host: www.quad.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quad/Graphics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quad/Graphics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Quad/Graphics
provider_slug: quad-graphics
slug: quad-graphics-domain-security
source_filename: quad-graphics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:02:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quad.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"microsoft.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssladmin.microsoft.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - microsoft\n  - openai\n  - twilio\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quad-graphics/security/quad-graphics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing
- Print
- Media
- Advertising
- Direct Mail
- Marketing Technology
- Retail Media
- Packaging
- Data
---

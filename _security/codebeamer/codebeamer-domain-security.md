---
api_specs:
- filename: codebeamer-openapi-generated.yml
  format: yaml
  label: Codebeamer REST API (Swagger v3)
  slug: codebeamer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codebeamer/openapi/_ae-authored/codebeamer-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: codebeamer.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 128 issue "pki.goog"
  - 128 issue "quovadisglobal.com"
  - 128 issuewild "digicert.com"
  - 128 issue "ssl.com"
  - 128 issue "sectigo.com"
  - 128 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ptc.com
  mta_sts: false
  mx: 1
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
  - miro
  - postman
  - stripe
  - webex
hosts:
- cert_expires: Feb 23 00:36:03 2027 GMT
  host: codebeamer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 22:08:20 2027 GMT
  host: support.ptc.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Codebeamer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Codebeamer, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Codebeamer
provider_slug: codebeamer
slug: codebeamer-domain-security
source_filename: codebeamer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codebeamer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:36:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: support.ptc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:08:20 2027 GMT\n  hsts: null\ndomains:\n- domain: codebeamer.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ptc.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"pki.goog\"\n  - 128 issue \"quovadisglobal.com\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issue \"ssl.com\"\n  - 128 issue \"sectigo.com\"\n  - 128 issuewild \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - postman\n  - stripe\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codebeamer/security/codebeamer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Application Lifecycle Management
- Requirements Management
- Software Engineering
- Test Management
- Risk Management
- DevOps
- PTC
---

---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 128 issuewild "sectigo.com"
  - 128 issue "sectigo.com"
  - 128 issuewild "digicert.com"
  - 0 issue "digicert.com"
  - 128 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: synchronoss.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: www.synchronoss.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Synchronoss Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synchronoss, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Synchronoss
provider_slug: synchronoss
slug: synchronoss-domain-security
source_filename: synchronoss-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.synchronoss.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: synchronoss.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 128 issuewild \"sectigo.com\"\n  - 128 issue \"sectigo.com\"\n  - 128 issuewild \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  - 128 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synchronoss/security/synchronoss-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- Personal Cloud
- Messaging
- Telecommunications
- White Label
- Data Backup
- Carrier Services
---

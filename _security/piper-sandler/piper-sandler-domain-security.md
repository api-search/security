---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issuewild "godaddy.com"
  - 0 iodef "mailto:informationsecurityalerts@psc.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pipersandler.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 21:13:59 2027 GMT
  host: www.pipersandler.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.pipersandler.com
  https: false
  https_record:
    present: false
- host: api.pipersandler.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Piper Sandler Companies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Piper Sandler Companies, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Piper Sandler Companies
provider_slug: piper-sandler
slug: piper-sandler-domain-security
source_filename: piper-sandler-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pipersandler.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:13:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: developer.pipersandler.com\n  https_record:\n    present: false\n  https: false\n- host: api.pipersandler.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pipersandler.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 iodef \"mailto:informationsecurityalerts@psc.com\"\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/piper-sandler/security/piper-sandler-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Investment Banking
- Institutional Brokerage
---

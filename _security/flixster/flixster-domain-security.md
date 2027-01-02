---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issuewild "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issuewild "COMODO RSA Organization Validation Secure Server CA"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flixster.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.flixster.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flixster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flixster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Flixster
provider_slug: flixster
slug: flixster-domain-security
source_filename: flixster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flixster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: flixster.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"COMODO RSA Organization Validation Secure Server CA\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flixster/security/flixster-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Movies
- Entertainment
- Showtimes
- Movie Ratings
- Ticketing
- Media
- Fandango
---

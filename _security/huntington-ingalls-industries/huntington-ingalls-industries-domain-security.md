---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "networksolutions.com"
  - 128 issuewild ";"
  - 0 iodef "dnsrequests@hii.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hii.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
hosts:
- cert_expires: Jan 18 02:30:13 2027 GMT
  host: www.hii.com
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
name: Huntington Ingalls Industries Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huntington Ingalls Industries, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Huntington Ingalls Industries
provider_slug: huntington-ingalls-industries
slug: huntington-ingalls-industries-domain-security
source_filename: huntington-ingalls-industries-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hii.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 02:30:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hii.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"networksolutions.com\"\n  - 128 issuewild \";\"\n  - 0 iodef \"dnsrequests@hii.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"identrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huntington-ingalls-industries/security/huntington-ingalls-industries-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Defense
- Fortune 500
- Manufacturing
- Shipbuilding
---

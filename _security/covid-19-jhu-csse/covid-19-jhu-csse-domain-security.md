---
description: ''
domains:
- bimi: false
  caa:
  - nat236919.github.io.
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: nuttaphat.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 00:50:53 2027 GMT
  host: nuttaphat.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Covid-19 JHU CSSE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Covid-19 JHU CSSE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Covid-19 JHU CSSE
provider_slug: covid-19-jhu-csse
slug: covid-19-jhu-csse-domain-security
source_filename: covid-19-jhu-csse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nuttaphat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 00:50:53 2027 GMT\n  hsts: false\ndomains:\n- domain: nuttaphat.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - nat236919.github.io.\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/covid-19-jhu-csse/security/covid-19-jhu-csse-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Health
- Public APIs
---

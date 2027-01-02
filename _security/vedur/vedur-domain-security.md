---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:report-abuse@globalsign.com"
  - 0 issue "digicert.com"
  - 0 issuewild "harica.gr"
  - 128 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  - 0 issue "harica.gr"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vedur.is
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
hosts:
- cert_expires: Feb 11 16:08:42 2027 GMT
  host: vedur.is
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vedurstofa Islands Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vedurstofa Islands, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Vedurstofa Islands
provider_slug: vedur
slug: vedur-domain-security
source_filename: vedur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vedur.is\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:08:42 2027 GMT\n  hsts: false\ndomains:\n- domain: vedur.is\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:report-abuse@globalsign.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"harica.gr\"\n  - 128 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vedur/security/vedur-domain-security.yml
summary_line: TLSv1.3
tags:
- Weather
- Meteorology
- Iceland
- Forecast
- Data
---

---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:noc@geosphere.at"
  - 0 issue "harica.gr"
  - 0 issuewild "harica.gr"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meteoalarm.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 13 10:06:56 2027 GMT
  host: meteoalarm.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MeteoAlarm (EUMETNET) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MeteoAlarm (EUMETNET), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MeteoAlarm (EUMETNET)
provider_slug: meteoalarm
slug: meteoalarm-domain-security
source_filename: meteoalarm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meteoalarm.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 10:06:56 2027 GMT\n  hsts: false\ndomains:\n- domain: meteoalarm.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:noc@geosphere.at\"\n  - 0 issue \"harica.gr\"\n  - 0 issuewild \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meteoalarm/security/meteoalarm-domain-security.yml
summary_line: TLSv1.3
tags:
- Weather
- Early Warning
- Europe
- Public Service
- Meteorology
---

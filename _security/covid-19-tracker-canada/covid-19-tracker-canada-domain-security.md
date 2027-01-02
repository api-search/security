---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: covid19tracker.ca
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 18:45:36 2027 GMT
  host: api.covid19tracker.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: COVID-19 Tracker Canada Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for COVID-19 Tracker Canada, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: COVID-19 Tracker Canada
provider_slug: covid-19-tracker-canada
slug: covid-19-tracker-canada-domain-security
source_filename: covid-19-tracker-canada-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.covid19tracker.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 18:45:36 2027 GMT\n  hsts: false\ndomains:\n- domain: covid19tracker.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/covid-19-tracker-canada/security/covid-19-tracker-canada-domain-security.yml
summary_line: TLSv1.2
tags:
- Health
- Public APIs
---

---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "telesec.de"
  - 0 issue "eunetic.de"
  - 0 issue "digicert.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "telesec.de"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bayern.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 23:15:20 2027 GMT
  host: geodaten.bayern.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 00:02:53 2027 GMT
  host: geodatenonline.bayern.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:26:06 2027 GMT
  host: geoservices.bayern.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freistaat Bayern (geodata) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freistaat Bayern (geodata), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Freistaat Bayern (geodata)
provider_slug: bayern-de
slug: bayern-de-domain-security
source_filename: bayern-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geodaten.bayern.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:15:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: geodatenonline.bayern.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:02:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: geoservices.bayern.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:26:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bayern.de\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"telesec.de\"\n  - 0 issue \"eunetic.de\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"telesec.de\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\
  \ []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bayern-de/security/bayern-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Geospatial
- Open Data
- OGC
- WMS
- WFS
- Germany
- Mapping
---

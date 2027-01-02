---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unc.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
hosts:
- cert_expires: Feb 20 14:34:26 2027 GMT
  host: www.unc.edu
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 22:45:40 2027 GMT
  host: dcr.lib.unc.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 22:45:40 2027 GMT
  host: catalog.lib.unc.edu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of North Carolina at Chapel Hill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of North Carolina at Chapel Hill, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of North Carolina at Chapel Hill
provider_slug: university-of-north-carolina-at-chapel-hill
slug: university-of-north-carolina-at-chapel-hill-domain-security
source_filename: university-of-north-carolina-at-chapel-hill-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unc.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:34:26 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: dcr.lib.unc.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 22:45:40 2027 GMT\n  hsts: false\n- host: catalog.lib.unc.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 22:45:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unc.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-north-carolina-at-chapel-hill/security/university-of-north-carolina-at-chapel-hill-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- United States
- North Carolina
- University of North Carolina System
- Association of American Universities
- Research Data
- Open Data
- Digital Library
- Library
- Course Catalog
- Identity Federation
- Geospatial
- Open Source
---

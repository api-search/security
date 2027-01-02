---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: angularjs.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Mar 14 18:48:46 2027 GMT
  host: angularjs.org
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 12:46:23 2027 GMT
  host: docs.angularjs.org
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 08:31:58 2027 GMT
  host: code.angularjs.org
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AngularJS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AngularJS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: AngularJS
provider_slug: angularjs
slug: angularjs-domain-security
source_filename: angularjs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: angularjs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 18:48:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: docs.angularjs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:46:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: code.angularjs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 08:31:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: angularjs.org\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/angularjs/security/angularjs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- End of Life
- Framework
- Frontend
- Google
- JavaScript
- Legacy
- MVC
- Open Source
- Single Page Application
---

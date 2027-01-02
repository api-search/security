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
  domain: versly.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 26 12:38:34 2027 GMT
  host: versly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TaskDock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaskDock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TaskDock
provider_slug: taskdock
slug: taskdock-domain-security
source_filename: taskdock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: versly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 12:38:34 2027 GMT\n  hsts: null\ndomains:\n- domain: versly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskdock/security/taskdock-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---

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
  domain: invisionapp.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 30 01:58:49 2027 GMT
  host: www.invisionapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: www.invisionapp.com.
  tls_version: TLSv1.3
- host: support.invisionapp.com
  https: false
  https_record:
    present: false
- host: projects.invisionapp.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: InVision Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InVision, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: InVision
provider_slug: invision
slug: invision-domain-security
source_filename: invision-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.invisionapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: www.invisionapp.com.\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 01:58:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.invisionapp.com\n  https_record:\n    present: false\n  https: false\n- host: projects.invisionapp.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: invisionapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invision/security/invision-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Design
- Prototyping
- Design Systems
- Collaboration
- Digital Product Design
- Deprecated
- Defunct
---

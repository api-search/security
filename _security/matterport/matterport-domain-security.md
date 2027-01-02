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
  domain: matterport.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - stripe
  - zendesk
hosts:
- cert_expires: Jan 27 15:18:11 2027 GMT
  host: www.matterport.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 15:18:11 2027 GMT
  host: matterport.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 15:03:37 2027 GMT
  host: api.matterport.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MatterPort Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MatterPort, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MatterPort
provider_slug: matterport
slug: matterport-domain-security
source_filename: matterport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.matterport.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:18:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: matterport.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:18:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.matterport.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:03:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: matterport.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - facebook\n  -\
  \ globalsign\n  - google\n  - microsoft\n  - miro\n  - stripe\n  - zendesk\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/matterport/security/matterport-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- 3D
- Digital Twin
- Spatial Data
- Real Estate
- Construction
- GraphQL
- SDK
- Computer Vision
- Property Intelligence
---
